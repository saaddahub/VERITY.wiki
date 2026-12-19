# Updates

Verity does not check for updates unless you turn it on in **Settings**.

When on, it fetches the release manifest (`latest.json`) from this repository's latest GitHub release. If a newer version exists, the status bar says so, and **Settings** offers to install it. Updates are verified against Verity's update signing key before installing; an unsigned or tampered update is refused.

To update by hand, download the newer installer from [Releases](https://github.com/saaddahub/VERITY/releases) and run it over the current install.

Your history, journal and settings are kept across updates.
