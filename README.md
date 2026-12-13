# cra-witness

<!-- mcp-name: io.github.menomemo/cra-witness -->

`cra-witness` is an experimental command-line tool for checking which
object files contributed code to a firmware build.

> A library contains `pkcs12_old.o`. Did any of its code make it into the firmware?

The linker map records which sections the linker kept and which it discarded.
The builder signs a summary of that map together with the firmware's SHA-256
hash. A reviewer can check the signed summary against the binary without
access to the source code.

## Quick start

You'll need Python 3.10 or later, OpenSSL and `ar`. The demo runs without
a cross-compiler or a firmware project.

```bash
git clone https://github.com/menomemo/cra-witness.git
cd cra-witness
python3 -m venv .venv
source .venv/bin/activate
python -m pip install .
cra-witness demo
```

The [demo](src/cra_witness/quickstart_demo.py) creates a synthetic ARM ELF
file, a GNU linker map and temporary signing keys. The map lists the code
from `pkcs12_old.o` under `Discarded input sections`. That explains the
`not_affected` result for the demo vulnerability.

It then checks the same build against two policies. Only the expected
library hash changes.

| Expected archive hash | Decision |
| --- | --- |
| Matches the signed hash | `ACCEPT` |
| Differs from the signed hash | `REJECT` |

Run `cra-witness demo --json` to see the reason for rejection.

## Check your own build

Start with a firmware binary and a linker map from the same build.
For example, when linking with GCC and GNU ld, add
`-Wl,-Map=build/firmware.map` to the link command.

### Sign the build

Generate a test key pair and sign the build in the same shell.

```bash
keys=$(mktemp -d)
cra-witness keygen --priv-out "$keys/private.pem" --pub-out "$keys/public.pem"

cra-witness attest \
  --bin build/firmware.elf \
  --map build/firmware.map \
  --priv-key "$keys/private.pem" \
  --pub-key "$keys/public.pem" \
  --openings-out "$keys/openings.json"
```

Share `build/firmware.elf` and `build/firmware.cra-witness.dsse.json` with
the reviewer. Keep the signing key (`private.pem`) and the records for
selective disclosure (`openings.json`) private.

### Verify the build

For this local example, use the public key you just generated. When reviewing
someone else's build, use a public key you trust for that builder.

```bash
cra-witness verify \
  --bin build/firmware.elf \
  --bundle build/firmware.cra-witness.dsse.json \
  --pub-key "$keys/public.pem"
```

The [verifier](src/cra_witness/verifier.py) checks the signature, the binary
hash and how many executable bytes the signed summary accounts for. It prints a JSON
report with an `overall_verdict` of `PASS` or `FAIL`.

To check library hashes against your own list, add
`--trusted-digests trusted.json --strict-trusted-digests`. The file maps
library names to approved SHA-256 hashes.

## Release policies

Use `cra-witness accept` to apply a [release policy](examples/release-policy.example.json).
Copy the example to `policy.json`, replace the placeholder hash and adapt
the component rules to your build.

```bash
cra-witness accept \
  --bin build/firmware.elf \
  --bundle build/firmware.cra-witness.dsse.json \
  --pub-key "$keys/public.pem" \
  --policy policy.json \
  --markdown-out receipt.md
```

The command writes a Markdown receipt and exits with `0` for `ACCEPT`
or `1` for `REJECT`.

The [GitHub Action](action.yml) supports `attest`, `verify` and `accept`.
For MCP clients, `cra-witness mcp` starts a [local server](src/cra_witness/mcp_server.py)
over standard input and output.

## Scope

The [map parsers](src/cra_witness/map_parsers.py) support GNU ld, LLVM lld
and Apple ld64. The [binary reader](src/cra_witness/binary_inspect.py)
handles ELF32, ELF64 and 64-bit Mach-O.

The reviewer relies on the builder's account of which objects were linked.
A valid signature cannot establish that the map was accurate. Build evidence
alone cannot establish runtime exploitability or compliance with the EU
Cyber Resilience Act.

## Tests

Use Python 3.11 or later for the test suite. The fixtures call
`/usr/bin/clang` and `/usr/bin/ar`.

```bash
python -m unittest discover -s tests -v
```

The [toolchain tests](tests/test_real_toolchains.py) skip the Arm GNU and
Zig cases when the compilers are unavailable. The Apple ld64 case runs
on macOS.

## License

[MIT](LICENSE)
