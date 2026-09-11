Verified tarballs only.

```
set -euo pipefail
ARCHIVE="TradePilot-G2-Governed-Chain-v0.4.0.zip"
EXPECTED="d229d03f2490f086d453bf7c42930241bea61bd535798eb919204add4f074a3f"
ACTUAL="$(sha256sum "$ARCHIVE" | awk '{print $1}')"
test "$ACTUAL" = "$EXPECTED" || { echo "FAIL: archive hash mismatch"; exit 1; }
```

Refuse merge if the received tarball does not match. Do not overlay G0 with G2.
