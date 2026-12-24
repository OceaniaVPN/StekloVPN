# Server URI exports

`BS.txt` and `CHS.txt` are output targets for the **local parser inside ZloyHapp**.

- The app downloads and parses each subscription on the device.
- JSON/Xray/Sing-box/Clash entries are converted into shareable server URIs.
- A JSON with multiple server outbounds produces multiple lines (a server group).
- The parser separates entries into `BS.txt` and `CHS.txt` and removes duplicates.
- The Worker does not parse subscriptions or publish these files.

**Security:** server URIs normally contain access credentials. Keep this repository private before enabling automatic uploads, or use sanitized test data only.
