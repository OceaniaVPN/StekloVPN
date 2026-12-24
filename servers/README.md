# Server export groups

The parser writes two plain-text subscriptions:

- `BS.txt`: the default group. URIs without a ЧС/CHS/blacklist label go here.
- `CHS.txt`: only URIs whose display remark contains a standalone `ЧС`, `CHS`, `black`, or `blacklist` marker.

A JSON document with multiple server outbounds is converted into multiple URI lines. Those lines stay together as a subscription group, not collapsed to a single URI.

The Worker keeps an aggregate per user/subscription in D1. To publish full URI values to this public repository, the Worker variable `PUBLISH_SERVER_URIS=true` must be explicitly set. VPN URIs include credentials; do not enable publication unless making them public is intentional.
