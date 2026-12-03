# releasetag

A release tag is kept only when the canary passed.

`ship` is the new rule. It writes `kept.txt` only when that rule passes. The copied tool `canarygate` is unchanged.

No API key. Python 3.11 or newer and the standard library.

## Run

```bash
python test_releasetag.py
```
