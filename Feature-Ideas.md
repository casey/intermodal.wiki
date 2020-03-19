### Timestamping

After the metadata manifest is implemented, add functionality to timestamp the manifest using opentimestamps or similar, and include the receipt file in the release alongside the manifest.

This might be useful for the following reasons:

- It can prove that the contents existed as of a certain point in the past. I.e. that they were not created at a later date and then backdated.

- If a release is signed with keys that are later revoked or compromised at a known date, but the release is timestamped before that date, it indicates that the signature is trustworthy, even though the keys have been revoked.

### Hardware Wallet Support

I'd like to add the ability to optionally sign releases, both so releases can be authenticated as having come from a particular person, and to allow releases to be updated in the future. Such updates would be opt-in on the part of recipients. The purpose of signatures would be to verify that the update was coming from the original creator of the release, or some other trusted party, not to implement a forced "auto-update" mechanism.

Bitcoin hardware wallets make managing public keys trivial, so it seems ideal to have a dedicated trezor/ledger app that would allow a user to sign releases with their key.