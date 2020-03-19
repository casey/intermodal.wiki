### Timestamping

After the metadata manifest is implemented, add functionality to timestamp the manifest using opentimestamps or similar, and include the receipt file in the release alongside the manifest.

This might be useful for the following reasons:

- It can prove that the contents existed as of a certain point in the past. I.e. that they were not created at a later date and then backdated.

- If a release is signed with keys that are later revoked or compromised at a known date, but the release is timestamped before that date, it indicates that the signature is trustworthy, even though the keys have been revoked.