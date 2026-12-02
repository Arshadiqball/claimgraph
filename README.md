# claimgraph

**Every sentence is a claim. Each claim needs a source span or stays unsupported.**

Splits an answer into claims. A claim is supported only when a source span is attached. Empty spans stay unsupported.

Python 3.11 or newer. The standard library is the whole dependency list. No API keys.

## Test

```bash
python test_claimgraph.py
```

## API

`split_claims`, `annotate`, `unsupported`

## License

MIT
