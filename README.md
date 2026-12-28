# LegFin updates

LegFin was called Ledgr up to version 0.9.2.

Release downloads for the LegFin Android app. This repository holds no source code.

The app checks `releases/latest/download/latest.json` and offers an update when a newer
version is published. Before installing, it verifies the APK's SHA-256 against
`latest.json` and checks that it is signed with the same certificate as the installed
app. Android itself also refuses any update with a different signature.

To install manually, download the APK from the latest release and open it on your phone.
Install it over the existing app; don't uninstall first, or you lose the data on that device.
