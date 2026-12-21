# Changelog

## Unreleased

### Added

- Add CONTRIBUTING.md (2026-12-02, `8781d15`)
- Add SECURITY.md (2026-12-02, `06d7f59`)
- Add CHANGELOG.md (2026-12-02, `1a8ac5c`)
- Add Wiki documentation link to README (2026-11-24, `687bd8c`)
- Add AGENTS.md and COMPONENT.tomL (2026-11-23, `d0016c2`)

### Changed

- tools-sigmaos v2.1: dual manifest dep parsing + check command (2026-11-24, `69de83a`)
- Upgrade tools-sigmaos.sh to v2 with interconnect commands (2026-11-24, `085cc5d`)
- SigmaOS fork branding (2026-11-23, `29d8346`)
- prevent double initialization of logger (2026-07-23, `10b439f`)
- don't print dead instance help logs from --no-duplicate (2026-07-20, `e649d24`)
- wait for remote process to exit before returning from kill (2026-07-20, `025c709`)
- service/notifications: emit NotificationClosed after Notify returns (2026-07-10, `4df562d`)
- io/ipchandler: stop reimplementing QVariant in ipc value slots (2026-07-09, `98b6d0b`)
- use QList<QJSValue> over QJSValueList (2026-07-08, `25eb04f`)
- fix UAFs in NMWirelessNetwork ap/setting destroy handler (2026-07-06, `ead3b00`)
- core/scriptmodel: represent members as a QJSValueList (2026-07-04, `a611932`)
- recompute WindowsetProjection.screens on each usage (2026-06-30, `1661ef1`)
- core/window: render a frame when re-enabling updatesEnabled (2026-06-12, `68c2c85`)
- wayland/lock: avoid creating lock surfaces for uninited wl screens (2026-06-04, `897fcda`)
- remove logs from crash template (2026-06-09, `d99d87d`)
