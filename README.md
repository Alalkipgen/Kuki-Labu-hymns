# Kuki-Labu hymns

Hymn updates for the [Kuki-Labu](https://github.com/Alalkipgen/Kuki-Labu)
hymn book app. This repository holds no source code and no hymn texts in
plain form — only release assets the app downloads when a reader taps
**Settings › Hymn updates**:

| Release | For | |
|---|---|---|
| `data-v<N>` (latest) | the released app | production update |
| `staging` (prerelease) | test APKs | replaced by each publish |

Each release has three files:

- `manifest.json` — what the update holds (data version, books, hymn
  counts) and the pack's size and SHA-256;
- `manifest.json.sig` — its ECDSA P-256 signature; the app trusts only
  the public key built into it;
- `hymns-v<N>-<hash>.klp` — the hymn pack, sealed (AES-256-GCM).

The app refuses an update whose signature, size, SHA-256 or contents do
not check out, and keeps the hymns it has.

## Publishing (owner)

Actions › **Publish hymn update** › Run workflow: `staging` first, check
it on a test APK, then `prod` (the `release` environment waits for the
owner's approval). The steps, rules and secrets are in the app
repository's [docs/DATA.md, "Hymn updates"](https://github.com/Alalkipgen/Kuki-Labu/blob/main/docs/DATA.md#hymn-updates).
