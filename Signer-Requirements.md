The Signer verifies and creates digital signatures for translations. For an overview of the entire signing process (not just what happens on the app) read the [Signing Overview](https://door43.org/en/dev/signing).

> [Interface](https://github.com/unfoldingWord-dev/ts-requirements/wiki#tssigner)

## Load Keys
The Signer must be able to load public and private keys that can then be used in the signing and verification process. Most often public keys will come in the form of a Signing Identity (SI). Please read the Signing Identity Format section in [Signing Overview](https://door43.org/en/dev/signing) for details on how the SI is structured.

## Verify Signatures
The Signer must be able to verify a signature given the public key and signed data.

## Sign Content
The Signer must be able to sign content using a private key

## Generate Deterministic Private Key
The Signer must be able to generate a deterministic private key using a string provided by the user.