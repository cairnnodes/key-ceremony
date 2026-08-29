# Remote signer

`horcrux` or `tmkms` holds the key; the node only requests signatures.

Before production: separate host, no public IP, per-height double-sign guard,
mTLS pinned, refuses stale heights.
