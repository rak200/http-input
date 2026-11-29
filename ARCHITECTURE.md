# Architecture

Why `rak200/http-input` is shaped the way it is. The reference for *what* each class does is
[`docs/`](docs/README.md); this is the half a consumer needs in order to judge whether the library
fits, and to understand the choices that are visible from outside it. RFC 0013 decided the chain,
and RFC 0014 the JSON tree.

## One mechanism: the constraint chain

Reading, verification and validation are one mechanism. Exactly one coercer opens a chain and fixes
the value's type, verifiers follow and check it, and a terminal ends it by deciding every failure's
fate: `value()` throws, `orNull()` and `orElse()` fall back, and `get()` collects into a validator.

**The grammar is fixed.** A terminal or a verifier before a coercer, a second coercer, `get()`
outside collect mode, or a pure enum without `byName` is a `LogicException`, because each is a
programmer error and never an input failure. There is no implicit `str()`.

## Failures are typed and deferred

A failure is an `Exception\InputException` that has not been thrown yet, and the terminal decides
its fate. `Missing` (absent) and `Invalid` (present, but failed) are a deliberate, catchable
distinction, with a subtype per constraint under `Invalid`.

Messages are field-agnostic predicates, such as `must be at least 1`, so that the collect bag can
key them by field. A nested failure carries its path relative to the field, through `at()` and
`nest()`: `tags.0`, `items.0.qty`.

## Assert by default, coerce opt-in

A bare scalar coercer accepts only a value that presents as its type: the text format on a flat bag
(`apply(..., typed: false)`), and the decoded PHP type in a JSON tree (`typed: true`). `coerce()`
admits any lossless representation, one step past `Filter::to*`. The domain coercers — temporal,
enum and json — always coerce from their carrier.

Bare `bool` accepts only `on` or absence, and `true` or `false`. Absence is a legitimate `false`
for it, which is how an unticked checkbox arrives.

## Immutable values, one stateful bag

`Rule` and `Accessor` return a new instance from every chain call, so a rule is a reusable value.
Only `Validator` is stateful, because it *is* the error bag.

## A pure core, with thin shortcuts

Everything reads the array handed to it. Only the superglobal shortcuts — `get`, `post`, `cookie`,
`server`, `env` and `request` — touch a superglobal, and each returns an *accessor*, never a
pre-terminated value. Keys are literal, never dot-paths.

## Coercion belongs to `rak200/utils`

The library has no coercion logic of its own. Type coercion is `rak200/utils`': `Filter` (`toStr`,
`toInt`, `toFloat`, `toBool`), `Dt::parseOrNull` and `Enum`, with key handling in its `Arr`. This
library adds the orchestration, so a coercion rule that is wrong is fixed in utils, not here. The
one sanctioned extension is the documented step past `Filter::toInt` for whole decimal text.

### One runtime dependency, against the estate's own rule

The shared PHP standard says **no runtime Composer dependencies**. http-input deviates: it requires
`rak200/utils` at runtime, for the delegation above. It is the prefer-library-over-native rule
applied across libraries, as in `rak200/caster`. This library is the request-layer companion that
keeps utils pure: utils holds the coercion rules, and this library reads a request with them.

## Not on Packagist

Consumers add this repository and `rak200/utils` as `"type": "vcs"` entries, and resolve versions
from git tags. Composer reads `repositories` only from the root project, so a consuming project
must list **both**, which the [README](README.md) shows.
