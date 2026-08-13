# Security and disclosure

This repository documents a multiplayer authorization issue, a defensive
host-side mod, and a controlled reproduction harness. The harness runs against
isolated game copies and test identities. It does not include packet
construction, serializer layouts, emulator binaries, proprietary game code,
game assets, saves, credentials, or captured Steam identifiers.

Do not use the findings or harness to access or interfere with a session you do
not own. Run the automated GSE lane only against the isolated host and client
created by the runner. Run the Valve lane only with controlled accounts and a
controlled host.

TVGS announced an upstream fix in Schedule I `v0.4.6f12` and credited the
[ifBars write-up](https://github.com/ifBars) in the
[official patch notes](https://store.steampowered.com/news/app/3164500/view/701024152480383217).
Update the game rather than relying on the defensive mod. Discuss newly
discovered bypasses or regressions privately with the repository owner instead
of opening a public issue containing live identifiers or weaponized traffic.
