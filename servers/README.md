# ZloyHapp parser exports

The local parser in ZloyHapp writes one file per subscription:

`servers/<subscription-name>_<id>.txt`

- `<subscription-name>` is a filesystem-safe version of the subscription name.
- `<id>` is a stable numeric ID allocated locally by the app (1, 2, 3, ...).
- Each file contains one supported URI per line.
- A JSON with multiple server outbounds is exported as a group of URI lines.
- On later hourly refreshes, the same file is updated, so the link stays stable.

The app receives the resulting GitHub file URL after a successful upload.

## Authentication

ZloyHapp must ask the user for a fine-grained GitHub token at first use. Grant only **Contents: Read and write** on the `OceaniaVPN/StekloVPN` repository. Do not hard-code a token into the APK.

## Important privacy warning

The repository is currently public. VLESS/VMess/Trojan/SS and similar URIs contain credentials. Every uploaded file is therefore public to anyone with the link (and potentially discoverable by browsing the repository). Use a private repository or only publish servers intended for public sharing.
