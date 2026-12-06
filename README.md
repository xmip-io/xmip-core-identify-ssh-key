# xmip-core-identify-ssh-key

Identify by SSH (Secure Shell) key: reads the fingerprint of the public key the peer presented, unverified, with the signature and session riding as proof for the second gate. A technology of [xmip-core-identify](https://github.com/xmip-io/xmip-core-identify).

The fingerprint is read as `xmip-core-library-ssh` reads it (`ssh::Fingerprint`), the one reader the SFTP transport and the ssh-key gate use. `xmip-service` does not link this identifier.

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.
