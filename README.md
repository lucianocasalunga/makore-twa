# Makoré — Android (TWA)

Android wrapper ([Trusted Web Activity](https://developer.chrome.com/docs/android/trusted-web-activity/))
for the **Makoré** end-to-end encrypted messenger — https://makore.libernet.app

Makoré is a standalone E2E communicator by LiberNet. Your identity is your Nostr key
(npub/nsec) — no e-mail, no phone number. One key, many doors: the same identity works
across Makoré, LiberMedia and the wallet.

- **Package:** `app.libernet.makore`
- **Website / PWA:** https://makore.libernet.app
- **Distribution:** [Zapstore](https://zapstore.dev) (Nostr app store)

## Build

```bash
./gradlew :app:assembleRelease :app:bundleRelease
```

Signing is provided at build time via Gradle properties
(`KEYSTORE_PATH`, `KEY_ALIAS`, `KEYSTORE_PASS`, `KEY_PASS`). The signing keystore is
**not** part of this repository.

## License

MIT — see [LICENSE](LICENSE).
