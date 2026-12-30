# Installation and runtime prerequisites

## Offline pattern

The bundled Holehe service-check fixture is normalized with Python's standard library. It requires no Holehe binary, email address, network access, or service account:

```bash
python examples/pattern.py
python -m unittest discover -s tests -v
```

## Optional Holehe tool

The README lists Holehe in historical fleet tooling but does not pin a release or dependencies. Follow the official [Holehe repository](https://github.com/megadose/holehe), verify its current release and supported Python version, and install the exact source revision and dependencies in an isolated environment. Record the dependency lock before claiming reproducibility.

Email-registration checks can reveal personal account associations. Test only email addresses you own or have explicit authorization to assess. Respect each provider's terms and rate limits; do not use the tool for bulk enumeration or account targeting. The fixture is synthetic and does not establish a live service result.

**Status: offline fixture runnable; Holehe install and live service checks remain unverified.**
