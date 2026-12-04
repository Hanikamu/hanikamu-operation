# Preflight: check an operation without executing it

**Status:** proposal
**Owner:** Nicolai
**Repo touched:** `hanikamu-operation` (0.4.0)

---

## TL;DR

Add `preflight!` and `preflight` to `Hanikamu::Operation`. They run the type checks, the form
validations and the guard, and stop before `execute`. A caller can then learn whether an operation
would be rejected right now without running it.

An operation must declare itself `preflightable` first. The declaration states that its form
validations and guard have no side effects; calling `preflight!` on an undeclared class raises.

A preflight answers "would this be rejected right now?". It does not promise a later `call!` will
succeed.

---

## Why

The main use case is an operation that a host application hands to a background job. The caller
enqueues the job and returns, and the three checks only run later, inside the job:

| Check | Error |
|---|---|
| Types (Dry::Types, at construction) | `Dry::Struct::Error` |
| Form validations | `Hanikamu::Operation::FormError` |
| Guard | `Hanikamu::Operation::GuardError` |

A rejection there is invisible to whoever enqueued the job. The usual workaround is to repeat the
guard rules at the enqueue site, and those copies drift from the guard they mirror.

With a preflight, the enqueue site runs the operation's own checks and gets the same errors a
synchronous `call!` would raise for them.

---

## Why it has to be opt-in

`call!` runs the checks before `execute`, and only `execute` is inside the transaction:

```ruby
within_mutex! do
  validate!               # form validations -> FormError
  guard!                  # guard block -> GuardError
  within_transaction! do
    execute
  end
end
```

A preflight is construction plus `validate!` plus `guard!`. That is only safe when the validations
and the guard are free of side effects, and the gem cannot verify that. A guard can reach any
method on the operation through `delegates`, including a memoized method that creates a record or
calls a third party so the guard can check the response. Running such a guard a second time repeats
the write.

So the class author has to state that the checks are safe to run on their own.

---

## The change

### API

```ruby
class Orders::CancelOrderOperation < Hanikamu::Operation
  preflightable                      # declares: form validations and the guard have no side effects

  attribute :order_id, Types::Integer
  # ...
end

Orders::CancelOrderOperation.preflight!(order_id: 1)  # => true, or raises
Orders::CancelOrderOperation.preflight(order_id: 1)   # => Success(true) / Failure(error)
```

`preflight!` and `preflight` mirror `call!` and `call`: the bang version raises
`Dry::Struct::Error`, `FormError` or `GuardError`; the other returns a monad and uses the same
whitelist as `call`.

### Implementation sketch (`lib/hanikamu/operation.rb`)

```ruby
class PreflightNotDeclaredError < ConfigurationError; end

class << self
  def preflightable
    @_preflightable = true
  end

  def preflight!(options = {})
    raise PreflightNotDeclaredError, "#{name} has not declared `preflightable`" unless _preflightable

    # Construction runs the Dry::Types checks and raises Dry::Struct::Error, as in call!.
    (options.empty? ? new : new(options)).preflight!
  end

  def preflight(options = {})
    Success(preflight!(options))
  rescue StandardError => e
    return Failure.new(e) if whitelisted_error?(e.class)

    raise e
  end

  attr_reader :_preflightable
end

def preflight!
  validate!
  guard!
  true
end
```

### Semantics

- **Runs, in this order:** the type checks, the form validations, the guard. Each stops the
  preflight when it fails, exactly as in `call!`.
- **Type errors are included.** The operation is a `Dry::Struct`, so `new(options)` raises
  `Dry::Struct::Error` for a wrong type or a missing attribute before any validation runs.
  `preflight` returns it as a `Failure`, because `hanikamu-service` already whitelists
  `Dry::Struct::Error`.
- **Does not run:** the mutex, the transaction, `execute`, the block check.
- **Advisory only.** State can change between the preflight and the real call, and `execute` can
  still fail. The real call re-runs every check under the mutex; that run stays authoritative.

---

## Design decisions

- **Opt-in with a hard error.** An undeclared class raises `PreflightNotDeclaredError` instead of
  running its checks, and it raises before the operation is constructed. The declaration is per
  class and not inherited, matching `within_mutex`, `within_transaction` and `block`: a subclass
  that adds its own guard has to make its own statement.
- **No mutex.** The preflight is a hint to the caller. Taking the lock would make the caller
  contend with the very job it is about to enqueue.
- **No rollback wrapper and no blocking of external calls.** Wrapping the preflight in a
  rolled-back transaction and blocking HTTP was considered. A rollback does not undo HTTP calls,
  enqueued jobs or Redis writes, and blocking HTTP means intercepting every client library per
  thread. Both would hide a guard that has side effects instead of removing them. The same two
  checks are cheap and useful in a host application's test suite; see "Guidance for host
  applications".
- **`preflight!`, not `call?`.** A Ruby method ending in `?` is expected to return true or false
  without raising, and the caller needs the error messages, which only the raising or monadic form
  carries.
- **The gem does not enqueue jobs.** Job classes, queues, retries and uniqueness are host
  application policy, and the gem has no ActiveJob dependency. The host composes the two steps:

  ```ruby
  Orders::CancelOrderOperation.preflight!(order_id: order.id)
  Orders::CancelOrderJob.perform_later(order_id: order.id)
  ```

---

## Guidance for host applications (README)

- **The guard contract.** Form validations and guards read state; they do not write to the
  database, call external services, call other operations or enqueue jobs. A check on the *result*
  of an external call belongs in `execute` and raises an `Hanikamu::Operation::Error` subclass,
  not a `GuardError`. This was implied before; the README should now say it, because
  `preflightable` depends on it.
- **Test the declaration.** For every class that declares `preflightable`, a spec should run
  `preflight!` and assert that nothing was written, no HTTP request was made, and no job was
  enqueued.
- **Do not preflight where a rejection must stay hidden**, for example an endpoint that must not
  reveal whether an account exists.

---

## Specs to add (`spec/hanikamu/operation_spec.rb`)

1. `preflight!` returns `true` when form and guard pass, and `execute` is not called.
2. Raises `FormError` on invalid input and `GuardError` on a failing guard, with the same `errors`
   as `call!`.
3. Raises `Dry::Struct::Error` on a type mismatch and on a missing attribute.
4. Does not acquire the mutex (spy on `redis_lock`) and does not open a transaction.
5. Raises `PreflightNotDeclaredError` on a class without `preflightable`, without constructing the
   operation or running any validation.
6. The declaration is not inherited by a subclass.
7. `preflight` returns `Success(true)`, returns `Failure` for type, form and guard errors, and
   re-raises `PreflightNotDeclaredError`.

---

## Release

1. Implement the change and specs.
2. Bump `spec.version` `0.3.1 -> 0.4.0`.
3. CHANGELOG `## [0.4.0]`: added `preflightable`, `preflight!` and `preflight`.
4. README: a "Preflight" section with the guidance above, and the guard contract in "Guard
   Conditions".

---

## Open questions

1. **Names.** `preflightable`, `preflight!` and `preflight` are proposals.

---

## Verification

- `make rspec` — the new preflight specs pass, and the existing specs pass unchanged.
- `make cops` — clean.
