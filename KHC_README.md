# KHC Remote Access – client

A KHC-branded build of [RustDesk](https://github.com/rustdesk/rustdesk) 1.5.5 for King's House Church remote support.

- **Upstream:** RustDesk 1.5.5 (commit `c8fcee54`), hbb_common `4aa4ed26`, vendored as-is in the first commit. Licence: **AGPL-3.0** (see `LICENCE`). The full source of every build is in this repository, as the AGPL requires.
- **KHC changes** (second commit), for branding and settings only:
  - name "KHC Remote Access", the KHC logo at the top left of the main window, KHC icons, and purple and gold colours
  - the KHC server and its public key built in; the API fallback points to the KHC server instead of RustDesk's public service
  - the update check is off (custom-client behaviour)
  - the build workflow is trimmed to Windows, macOS, Linux and Android
- **Builds are unsigned and for testing.** This build points at a private test-lab server.
- "RustDesk" is a trademark of its owners. This build is not affiliated with or endorsed by them.

Build: Actions → "KHC Remote Access – build branded client" → Run workflow.
