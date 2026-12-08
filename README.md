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

The private MissCal source repository owns the publishing workflows:
- A verified push to `main` can publish the next stable release and update `version.json`.
- A successful verification build for the trusted development pull request can publish a signed prerelease and update only `development.json`.
- Both workflows verify the APK signature against the currently published stable APK and calculate SHA-256 before changing update metadata.
- The private repository uses protected Actions secrets for the permanent signing key and update-repository write token. These values must never be copied into this public repository or the APK.

## Development channel
- `version.json` remains the stable production channel and is never overwritten by development builds.
- `development.json` is the opt-in in-app development channel. Its APKs are GitHub prereleases, not stable releases.
- Development APKs must be signed with the same permanent certificate as the currently published stable APK. The build checks the certificate and SHA-256 before publishing.
- Version codes are monotonic across both channels. The stable publishing workflow reads the development version code before choosing its next version code, allowing stable releases to upgrade a development installation.
- In MissCal, choose **Pengembangan** in the in-app update panel to check and install the latest development build. Android still requires the user to confirm installation.
- If a signing or publishing secret is missing or the certificate does not match, the workflow fails closed and does not publish update metadata.
