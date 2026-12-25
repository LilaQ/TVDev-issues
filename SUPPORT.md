# Support

Use the [Issues tab](https://github.com/LilaQ/TVDev-issues/issues) for help with TVDev, report reproducible bugs or suggest features. Include the TVDev and iOS/iPadOS versions, the LG television model and firmware version, the selected connection mode, which step fails, and any non-sensitive error message. Do not post passwords, keys, passphrases, session identifiers, IP addresses or private screenshots.

## Connection

For standard Developer Mode, the TV must be awake and on the same local network; enable the official LG Developer Mode app and its Key Server on a compatible unrooted television. TVDev checks the selected private IP, the public device descriptor if available, and official ports 9922 and 9991. Port reachability is not proof of an authorized connection. The UPnP server label is not a firmware version. Follow the [official LG Developer Mode setup](https://webostv.developer.lge.com/develop/getting-started/developer-mode-app). Do not install or activate Developer Mode on a rooted television. TVDev does not root or modify TVs to enable SSH.

Existing SSH read-only mode requires the owner's already-configured SSH credentials and explicit host fingerprint approval. It supports read-only system, inventory and resource diagnostics; it does not launch or install apps, or extend sessions.

Developer Mode features and individual requests depend on the TV's firmware and permissions. TVDev provides a simulated demo for exploring the workflows without contacting a television. When using the official Developer Mode workflow, verify a session extension in LG's official app before relying on the updated date. TVDev 1.0 does not install or download packages. No purchases or downloads of third-party TV software are supplied by TVDev.
