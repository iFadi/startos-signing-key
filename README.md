# StartOS package signing key — Fadi Asbih

Every StartOS package (`.s9pk`) I publish is signed with this one Ed25519 key. Use this page to
check that a package, or a key a registry offers you, is really mine.

| | |
|---|---|
| Public key | [`signing-key.pem`](signing-key.pem) |
| Fingerprint | `SHA256:YuMTiezqh6RusKEu0NorSWgUjBbDbOlHuWBnhmcsaN8` |
| Type | Ed25519, PEM |
| In use since | 2026-09-08 |

```
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEAhR76mkHZOw7i1KYlHyvE7px3cdrMCByRslFIJSPaDis=
-----END PUBLIC KEY-----
```

## Packages signed with it

- [Tang key server](https://github.com/iFadi/tang-startos) (`tang`), from 15.0.0:3
- [PyBLOCK BLAKE2b Supplier](https://github.com/iFadi/pyblock-blake2b-supplier)
  (`pyblock-blake2b-supplier`), 1.0.0:16 only. Earlier releases were signed with an older key
  that is no longer used. The package was retired in December 2026; there will be no further
  releases.
- Further packages as they are published

## My registry

<img src="registry/icon.png" alt="iFadi registry icon" width="96" align="right">

All of these packages are in my StartOS registry, **iFadi**, at `https://start9.asbih.com`. Add it on your
server under **System → Registries → Add registry**. The registry offers this key for trust; the
key it offers must have the fingerprint above.

The registry shows the icon on the right: a galleon with a skull over crossed keys. The source is in
[`registry/`](registry/) as SVG and PNG.

Each package repo carries the same `signing-key.pem` and fingerprint. If a copy anywhere differs
from this page, do not trust it.

## Trust it on your StartOS server

1. Open **System → Trusted Keys → Add key**.
2. Paste the public key above and give it a label, e.g. `Fadi Asbih packages`.
3. Open **⋮ → View details** on the new row and check the fingerprint matches the one above.

A new key is trusted for **service packages only**. Leave **StartOS updates** off: StartOS
updates come from Start9, never from me.

When StartOS shows an unknown signer on one of my packages, compare the fingerprint it shows with
the one above before you install.

## Check the fingerprint yourself

```sh
openssl pkey -pubin -in signing-key.pem -outform DER | openssl dgst -sha256 -binary | base64 | tr -d '='
```

Prints `YuMTiezqh6RusKEu0NorSWgUjBbDbOlHuWBnhmcsaN8`.

## If the key changes

A new key would be announced here, with the date from which it signs and, if the old key was
compromised, a clear note that it is revoked. Until then, treat a package signed by any other
key as not mine.
