# CLAUDE.md

Guidance for Claude Code when working in this repository.

@.rak200/CONVENTIONS.md
@vendor/rak200/coding-standard-php/CONVENTIONS.md

> If `.rak200/` is empty, the clone skipped its submodule:
> `git submodule update --init --recursive`. If the second import is missing, run
> `composer install` — PHP development needs it anyway.

## What this repository is

**rak200/http-input** is a PHP 8.4+ library for strict, typed reading and validation of HTTP
request data: `$_GET`, `$_POST`, cookies, server, env and JSON bodies. Reads flow through a
**constraint chain** (RFC 0013): one coercer fixes the value's type, verifiers check it, and a
terminal decides each failure's fate. Coercion is delegated to `rak200/utils`. Why it is shaped
this way is [ARCHITECTURE.md](ARCHITECTURE.md); what each class does is [docs/](docs/README.md).

## Architecture

```
src/
├── Input.php          # static entry facade: from(), validate(), superglobal shortcuts
├── Rule.php           # the free-standing chain: coercers, verifiers, flags
├── Accessor.php       # a Rule bound to (source, key), plus the terminals
├── Validator.php      # collect mode: the shared error bag
├── Gate.php           # form-level cross-field gate (Validator::requires())
├── Schema.php         # JSON tree combinators: object() / listOf() (RFC 0014)
├── Result.php         # schema validation outcome: path-keyed bag + valid()
├── Outcome.php        # result of applying a Rule to one value
├── Constraint.php     # verifier contract for custom rules
├── Violation.php      # field-agnostic failure a Constraint returns
└── Exception/         # InputException hierarchy: Missing, Invalid and one subtype per constraint
tests/                 # mirrors src/, except Rule's tests, split per coercer (RuleIntTest, …)
└── Fixture/           # test enums, and the stream wrapper that stands in for php://input
docs/                  # one page per unit, indexed by docs/README.md
```

## Where the rules are

In the two imports above, and where each kind of decision is written: the library's design in
[ARCHITECTURE.md](ARCHITECTURE.md), a class's reasons in its docblock and beside the lines they
explain, a configured value's at the configuration, what a consumer needs in `docs/`, and pending
work in [ROADMAP.md](ROADMAP.md). This file restates none of them.

The ones this repository is asked to break most often:

- **The chain grammar is fixed**: one coercer opens a chain, and misusing it is a `LogicException`,
  never an input failure — [ARCHITECTURE.md](ARCHITECTURE.md), *One mechanism: the constraint
  chain*.
- **No coercion logic lives here**: a coercion rule that is wrong is fixed in `rak200/utils` —
  [ARCHITECTURE.md](ARCHITECTURE.md), *Coercion belongs to `rak200/utils`*.
- **Keys are literal, never dot-paths** — [ARCHITECTURE.md](ARCHITECTURE.md), *A pure core, with
  thin shortcuts*.
- **A test that writes a superglobal carries `#[BackupGlobals(true)]`**, and one that replaces the
  `php` stream wrapper restores it in a `finally` — the docblocks on `tests/InputTest.php` and
  `tests/Fixture/PhpStreamMock.php`.
