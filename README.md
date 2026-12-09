# Random

A pseudorandom value generation library for the Mozhi programming language.

## Installation

```sh
mz install github:crossberry-in/Random
```

## Import and usage

```mz
import random

random.seed(12345)

let number = random.int(1, 100)
let decimal = random.float()
let flag = random.bool()
let numbers = random.int_array(5, 1, 10)
let decimals = random.float_array(5)

echo(number)
echo(decimal)
echo(flag)
echo(numbers)
```

## Current API

| Function | Description |
| --- | --- |
| `seed(value)` | Set the PRNG seed |
| `reset_seed()` | Reset the seed to the default value |
| `next_int()` | Generate the next raw PRNG integer |
| `int(min, max)` | Inclusive random integer |
| `float()` | Floating-point value in [0, 1) |
| `range(min, max)` | Inclusive integer range |
| `bool()` | Random boolean |
| `int_array(count, min, max)` | Array of random integers |
| `float_array(count)` | Array of random floats |

## PRNG and security

The current implementation uses the Park–Miller minimal standard generator. It is deterministic: the same seed produces the same sequence. Its default seed is `1`; call `random.seed(value)` to select another sequence.

**Security warning:** this generator is not cryptographically secure. Do not use it for passwords, authentication tokens, session identifiers, API keys, encryption keys, or other security-sensitive values.

Secure key-generation functions are planned, but are **not implemented in this release**. They must use an operating-system cryptographically secure random source (CSPRNG), not this seeded PRNG. Until that secure backend is implemented and tested, this package must not be used to create production secrets.

## Planned API

The following is a roadmap, not currently callable API:

- `random.api_key(prefix, length)` — formatted key with prefixes such as `sk`, `sk_live`, `sk_test`, `api`, `secret`, `live`, `test`, or a custom prefix such as `nx`.
- `random.secret(length)` — secure secret string.
- `random.token(length)` — secure token.
- `random.uuid()` — UUID generation.
- `random.hex(length)` — secure hexadecimal value.
- `random.base64(length)` — secure Base64 value.
- `random.env_value(length)` — secure value suitable for an environment variable.

Example of the intended API (not yet available):

```mz
import random

let api_key = random.api_key("sk", 32)
let live_key = random.api_key("sk_live", 48)
let app_key = random.api_key("nx", 64)
let secret = random.secret(64)
let token = random.token(32)
let id = random.uuid()
```

A generated prefix only controls the string format. It does not make a key valid for, or authenticated by, any third-party service.

See [ROADMAP.md](ROADMAP.md) for planned work.

## Tests

Run the test file with your installed Mozhi runner:

```sh
mz run tests/random.mz
```
