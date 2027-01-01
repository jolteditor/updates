# updates.jolteditor.com

The addresses where [Jolt](https://github.com/jolteditor/jolt) looks for new versions, and the scripts that install it.
Everything in `site` is served as it is. **A push to `master` puts it online.**

| Address | What is there |
|---|---|
| `/install.sh` | Installs Jolt on macOS and Linux |
| `/install.ps1` | Installs Jolt on Windows |
| `/stable.json`, `/canary.json` | The newest version of each channel, for the updater |
| `/stable.txt`, `/canary.txt` | The same for the install scripts |

The last four redirect to GitHub. A new version needs no change or deployment here.

- **Stable** leads to the release that GitHub marks as the latest. To take back a bad one, mark it as a pre-release on GitHub:
  the one before it is then the latest again.
- **Canary** leads to Jolt's [canary-feed branch](https://github.com/jolteditor/jolt/tree/canary-feed).
  The release job updates the files together after verifying a versioned pre-release. Each feed points at the exact
  download URLs for its build. Push and verify the seed branch before deploying these redirects.

**These addresses have to stay.** They are built into every copy of Jolt, so they can lead somewhere else but not go away.

The updater only takes what is signed with a key of Jolt's developers, wherever it comes from. The install scripts have no
such check: whoever can change this repository decides what they do.

## Changing the scripts

Jolt's workflow `packages.yml` installs its packages with the scripts of this repository, on all three systems. After a
change here, run it by hand on Jolt's `master`. To try a script against files of your own, put them on a local server with a
`stable.txt` and set `JOLT_UPDATES` to its address. It has a line for each platform:
`macos-aarch64 <SHA-256> <address>`.

## Hosting

A project on Cloudflare Pages with this repository, the production branch `master`, no build command, and `site` as the
output folder. Pages reads `_headers` and `_redirects`. The DNS record of updates.jolteditor.com is set to "DNS only":
Cloudflare's protection against bots, which can't be turned off for a single address on the free plan, may otherwise ask the
updater to prove that it is human.

## License

Apache 2.0, see [LICENSE](LICENSE).
