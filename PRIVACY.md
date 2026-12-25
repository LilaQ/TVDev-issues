# TVDev Privacy Policy

TVDev is provided by Jan Sallads. This policy describes how the app handles information.

TVDev connects to a television explicitly selected by the user on a local network. Before pairing, its optional network diagnosis requests the television's public device description (if available) and checks the official Developer Mode ports at the selected private local address. Results are used only on the device. It does not broadcast to discover other televisions or send connection data to the developer.

Paired TV names, addresses, pinned SSH host fingerprints, connection mode, port/username for a configured existing SSH connection, and the last confirmed session expiry remain in local preferences. The Developer Mode key and passphrase, or existing SSH password entered by the user, are stored in the device-only Apple Keychain and used only to authenticate to the paired TV. Forgetting the TV removes saved credentials and corresponding reminders. Diagnostics and application inventory are displayed locally; they are not sent to the developer.

When a user explicitly requests a Developer Mode session expiry check, the existing session identifier is read from the paired TV and sent over HTTPS only to LG's official Developer Mode service. It is not persisted or logged by TVDev; LG handles its own service under its own policies. Notifications are optional local notifications based on the last verified expiry, not constant background polling.

When a user explicitly selects an authorized developer package via an HTTPS URL, TVDev requests the user-selected URL from its source server (which receives normal web-request metadata), and performs bounded local validation and SHA-256 integrity checking. App package content is not sent to the developer, and is sent only to the selected TV when installation is explicitly confirmed. Existing SSH mode does not permit installation or launching.

TVDev has no developer-operated backend, analytics or advertising. Apple handles App Store distribution and payment under Apple's own policies. The app does not collect data for marketing. If you choose to report an issue on GitHub, GitHub handles your submission separately; please never post sensitive details publicly.

For privacy or support questions, see [support](https://github.com/LilaQ/TVDev-issues). This policy is effective 25 December 2026.
