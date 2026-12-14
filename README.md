# kebox

kebox validates JSON Web Tokens for key confuse and reports problems in a stable, sortable format.

Key confuse checks for JSON Web Tokens (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## The problem

The payload is only encoded, not encrypted, unless it is a JWE. That alone justifies a check. Add the fact that base64url drops padding, so standard base64 decoders may fail.

## Quick start

```sh
python -m kebox sample.jwt
```

From code:

```python
from main import run

code = run(["--json", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Exp, nbf and iat are seconds since the epoch, not milliseconds.
- Alg none must be rejected, or anyone can forge a token.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret.
- Clock skew between issuer and verifier needs a small leeway.

## Setup

```sh
pip install git+https://github.com/tahuq/kebox
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N tokens |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |

## Not supported

No automatic repair of broken tokens; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

The payload is only encoded, not encrypted, unless it is a JWE. Base64url drops padding, so standard base64 decoders may fail. Exp, nbf and iat are seconds since the epoch, not milliseconds. Alg none must be rejected, or anyone can forge a token. HS256 and RS256 confusion lets a public key be used as an HMAC secret. Clock skew between issuer and verifier needs a small leeway.

## Example run

```
[FIXABLE] kebox token=1 the payload is only encoded, not encrypted, unless it is a J
[FIXABLE] kebox token=2 base64url drops padding, so standard base64 decoders may fai
[WARN] kebox token=3 exp, nbf and iat are seconds since the epoch, not millisecon
[OK] kebox token=4 alg none must be rejected, or anyone can forge a token
[OK] kebox token=5 HS256 and RS256 confusion lets a public key be used as an HM
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
