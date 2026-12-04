# MissCal Update Channel

This public repository distributes official MissCal Android update metadata and signed APK releases only. The MissCal application source code remains in a separate private repository.

## Security
- Install updates only when the APK is signed with the same persistent production signing key as the installed app.
- The app verifies the APK SHA-256 before opening Android's package installer.
- Android always controls final installation confirmation; silent installation is not supported.
- Never upload keystores, passwords, service credentials, or signing secrets here.

## Release process
1. Build a release APK from the private MissCal source repository using the protected production signing key.
2. Increase `versionCode` and set `versionName`.
3. Attach the APK and its SHA-256 checksum to a GitHub Release in this repository.
4. Publish `version.json` with the exact release version, APK URL, checksum, and release notes URL.
5. Test upgrade and local-data preservation before distributing the release.

No installable APK is published yet. Do not treat this repository as an active update until a signed release has passed the release checklist.


## Automated publishing from the private repository

The private repository contains a manually triggered GitHub Actions workflow at `.github/workflows/publish-update.yml`. It builds a release APK using the existing permanent signing secrets, verifies the APK signature, creates a release here, calculates SHA-256, and only then changes `version.json` to `published`.

Before using it, add a repository Actions secret named `MISSCAL_UPDATE_TOKEN` in `MChat-Android/MissCal`. The token must belong to an account that can write Contents and Releases in `MChat-Android/MissCal-Update`. Keep the existing signing secrets private and unchanged.

Run **Publish MissCal In-App Update** manually from the Actions tab in the private repository. Supply a version code greater than the installed app's version code and a semantic version name. Publishing is deliberately manual; normal source commits do not publish a public release.
