# Random — Roadmap

This document describes planned work. Items below are not implemented unless they are listed in the current API in README.md.

## 1. Existing deterministic PRNG

- Keep the current Park–Miller generator and its reproducible seeded behavior.
- Preserve regression tests for state advancement, reseeding, ranges, and arrays.
- Clearly label this generator as non-cryptographic.

## 2. Cryptographically secure random backend

Before adding security-sensitive string APIs, implement and test an operating-system CSPRNG backend supported by Mozhi's runtime and target platforms.

Requirements:
- Use the operating system's cryptographic random source.
- Fail closed if secure randomness is unavailable; never silently fall back to the seeded PRNG.
- Handle partial reads and system errors correctly.
- Keep secure generation separate from `seed()` and the deterministic PRNG state.
- Add tests for output length, encoding, error handling, and platform support. Tests must not claim to prove entropy quality.

## 3. Formatted API keys

Planned function:

```mz
random.api_key(prefix, length)
```

Candidate prefixes:
- `sk`
- `sk_live`
- `sk_test`
- `secret`
- `api`
- `live`
- `test`
- custom values such as `nx`

The prefix is a format label only. The generated value is not automatically accepted by OpenAI, Stripe, or any other service.

## 4. Secure value utilities

Planned APIs:
- `random.secret(length)`
- `random.token(length)`
- `random.uuid()`
- `random.hex(length)`
- `random.base64(length)`
- `random.env_value(length)`

Define whether each length means bytes or encoded characters, document the alphabet and encoding, and validate invalid lengths and prefixes.

## 5. Additional utilities

Potential follow-up features:
- configurable alphabets (alphanumeric, lowercase, uppercase, digits)
- custom prefix and suffix
- batch generation
- shuffle and choice
- duplicate checks for generated batches
- safe examples for writing generated values into local environment files

## 6. Release plan

1. Stabilize current numeric API and tests.
2. Add the runtime CSPRNG capability and platform tests.
3. Implement secure string and byte utilities.
4. Add formatted API key generation.
5. Add UUID, hex, Base64, and environment-value helpers.
6. Expand documentation and security review.
7. Release a new package version only after the secure backend is implemented and tested.
