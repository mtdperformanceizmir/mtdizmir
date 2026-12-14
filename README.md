# MTD ECU Diagram Updates

This public repository is the official Velopack update channel for **MTD ECU Diagram**.

## Update source

`https://github.com/mtdperformanceizmir/mtdizmir`

The desktop application uses this repository's **GitHub Releases** through Velopack. No separate hosting account or custom domain is required.

## Publishing a version

1. Build the Windows application with the project's `build_windows.bat` script.
2. Open the `output` folder created by the build.
3. Create a GitHub Release whose tag matches the application version, for example `v3.5.0`.
4. Attach **all files** from `output` to that release without renaming them.
5. Publish the release.

Keep previous releases and their assets available so existing installations can update reliably.

## Distribution and security

- Release assets are public and may be downloaded by anyone.
- This repository is for release assets, not application source code.
- Never upload signing private keys, access tokens, customer data, private license keys, or other secrets.
- License activation and entitlement checks must remain separate from the public update channel.

A repository without a published Velopack release does not yet provide a live application update.
