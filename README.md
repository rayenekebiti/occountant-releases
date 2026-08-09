# Occountant — Update Distribution

Public host for Occountant desktop update assets: `manifest.json`, `Occountant-update.zip`, `manifest.sig`.
The application source lives in a separate private repository. Updates are Ed25519-signed; the app
verifies the signature (and SHA-256) before installing — GitHub hosting is not the trust boundary.