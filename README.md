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

## API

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

The initial implementation uses the Park–Miller minimal standard generator. It is deterministic: the same seed produces the same sequence. Its default seed is `1`; call `random.seed(value)` to select another sequence.

**Security warning:** this generator is not cryptographically secure. Do not use it for passwords, authentication tokens, session identifiers, encryption keys, or other security-sensitive values.

## Tests

Run the test file with your installed Mozhi runner:

```sh
mz run tests/random.mz
```

This first implementation focuses on numeric random values. String, UUID, byte, shuffle, and cryptographic-random APIs are not included yet.
