# Alternet.EczaneVPN.Releases

Release artifacts (installers) for the **EczaneVPN** desktop client.

> This repository is **artifact storage only**. It holds the built installers as
> GitHub Releases. It contains **no source code**.

## How updates actually work

The desktop client does **not** poll this repository. Distribution is gated by the
**Mercury API**:

1. The app asks Mercury for the current release (`me/update`, authenticated).
2. Mercury decides the target version, enforces force-latest, and returns the
   **download link** — which points at an asset published here.
3. The app downloads, verifies, and installs.

So GitHub is the dumb file host; Mercury is the control plane (which version,
who gets it, force-upgrade). Downloading an installer directly grants nothing —
the client is inert without a valid Mercury account (credentials and entitlement
come from the API at runtime, never from the binary).

## Versioning

Calendar + commit hash, no `v1/v2`:

- **Display:** `YYYY.0M.<short-hash>` (e.g. `2026.06.a1b2c3d`) — a screenshot maps
  straight to the exact commit.
- **Numeric FileVersion:** `YYYY.M.D.HHmm` — orderable, used for the force-latest
  `minVersion` comparison.

## Publishing

Releases are pushed here by the automation in the desktop repo
(`Alternet.EczaneVPN.Desktop`): `make release` builds the installers and runs
`gh release create` against this repo. Nobody uploads by hand.

## Assets per release

| Asset | Purpose |
|---|---|
| `EczaneVpnSetup-<ver>.exe` | The installer (app + openvpn + wintun + driver; installs the .NET 10 runtime only if the machine lacks it). One file serves both first-install and update. |

The release notes also carry the installer's **SHA256** — the client verifies the
download before installing.
