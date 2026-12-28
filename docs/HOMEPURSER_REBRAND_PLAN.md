# HomePurser rollout (HP-56)

HomePurser uses a fresh app identity. Install it alongside the previous app and sign in again. Its connection records, settings, and caches start empty. The old installation can remain available while the new setup is checked. HomePurser does not transfer credentials, preferences, or user data.

## Local setup

- **Android** uses `pl.onegeekypal.homepurser` for the Kotlin namespace, with public placeholder app ID `com.example.homepurser` and Debug ID `com.example.homepurser.debug`. Set `homepurserApplicationId`, `homepurserOAuthCallbackHost`, and `homepurserOAuthClientId` in your ignored `local.properties` when needed. For a signed build, choose your own application ID and configure Digital Asset Links on a domain you own with that ID and the signing certificate fingerprint. See [Android OAuth setup](ANDROID_OAUTH_SETUP.md).
- **iOS** uses `com.example.homepurser` as the Release placeholder and `com.example.homepurser.<team-or-local>` as the Debug default. Start from [Local.xcconfig.example](../HomePurseriOS/Local.xcconfig.example) and set the `HOMEPURSER_*` keys privately. The default Debug return is `com.example.homepurser.debug://oauth/callback`. For a signed Release build, provision your bundle ID on your Apple team and configure Associated Domains and the matching association file. See [iOS OAuth deployment](../HomePurseriOS/OAUTH_DEPLOYMENT.md).
- The Home Assistant API and HTTPS callback path formats stay the same. Update your OAuth client metadata and hosted link associations for the fresh identity. Test Debug and Release sign-in against a test server before enabling a rollout. Keep the prior app's callback registration available if you still use it.
- Fresh storage includes a new Android secure preferences name, iOS Keychain service and install marker, and avatar cache. The new bundle and application IDs also give the apps separate containers for the connection catalog, dashboard layouts, agenda cache, and preferences.

## Repository cutover

- [PR #27](https://github.com/onegeekypal/HomePurser/pull/27) merged before the in-place rename to `onegeekypal/HomePurser`. The public repository kept ID `1495002260`, its `main` branch, and its pull request and issue history.
- The previous `onegeekypal/unofficial-ha-client` URL redirects to the canonical repository. The old PR, issue, advisory and main tree URLs redirect too. Git reads against both URLs returned the same `main` commit. Keep the former slug available for redirects. [GitHub rename behavior](https://docs.github.com/en/repositories/creating-and-managing-repositories/renaming-a-repository)
- The repository rulesets, collaborator access, Actions policy and fork approval, secret scanning and push protection, and Dependabot settings matched the pre-rename snapshot. The required checks are `Lint & policy`, `Android build & tests`, and `iOS build & tests`.
- The GitHub integration resolves PR #27 at the canonical URL. Linear retains the `HP` key, and HP-56 is in Verification pending maintainer acceptance. The renamed repository's PR checks provide a hosted check of the cutover.

Existing clones can update their local origin after confirming it points to this repository. A remote can be shared by linked worktrees.

```bash
git remote set-url origin https://github.com/onegeekypal/HomePurser.git
git ls-remote origin refs/heads/main
```

If validation reveals a cutover problem, coordinate any rollback with the maintainer. Restore the former public slug and metadata, revert the canonical link changes, and recheck remotes, protections, CI and Linear. Keep the previous app installed if the fresh setup needs rollback, and restore hosted callbacks as needed. App publication, production signing and hosted callback changes are separate actions.
