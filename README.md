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

The stable channel is published through `version.json`. The separate `development.json` channel starts as `not_published` and is updated only by a successful signed development build from the trusted MissCal source pull request.


## Automated publishing from the private repository

The private repository contains a manually triggered GitHub Actions workflow at `.github/workflows/publish-update.yml`. It builds a release APK using the existing permanent signing secrets, verifies the APK signature, creates a release here, calculates SHA-256, and only then changes `version.json` to `published`.

Before using it, add a repository Actions secret named `MISSCAL_UPDATE_TOKEN` in `MChat-Android/MissCal`. The token must belong to an account that can write Contents and Releases in `MChat-Android/MissCal-Update`. Keep the existing signing secrets private and unchanged.

Run **Publish MissCal In-App Update** manually from the Actions tab in the private repository. Supply a version code greater than the installed app's version code and a semantic version name. Publishing is deliberately manual; normal source commits do not publish a public release.


## Development channel
- `version.json` remains the stable production channel and is never overwritten by development builds.
- `development.json` is the opt-in in-app development channel. Its APKs are GitHub prereleases, not stable releases.
- Development APKs must be signed with the same permanent certificate as the currently published stable APK. The build checks the certificate and SHA-256 before publishing.
- Version codes are monotonic across both channels. The stable publishing workflow reads the development version code before choosing its next version code, allowing stable releases to upgrade a development installation.
- In MissCal, choose **Pengembangan** in the in-app update panel to check and install the latest development build. Android still requires the user to confirm installation.
- If a signing or publishing secret is missing or the certificate does not match, the workflow fails closed and does not publish update metadata.
