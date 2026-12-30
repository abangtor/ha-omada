# Upstream synchronization

Merged upstream `zachcheatham/ha-omada` `dev` through `f493b31`, including
release 0.11.0 and changes after that release:

- Keep Omada 6 client commands on the private API; use OpenAPI for other client requests.
- Import ScannerEntity from the public device_tracker module.
- Use DeviceInfo.name rather than deprecated default_name for client devices.
- Handle expired or invalid credentials through Home Assistant reauthentication.
- Fix client block requests and add separate global and partial WLAN optimization.
- Fix bandwidth and PoE sensor edge cases and align entity names with Home Assistant.
- Declare Home Assistant 2025.12.0 as the minimum supported version.

The fork retains its force-provision button and Marketplace metadata/branding.
Offline regression checks execute isolated source functions with mocked request
methods; no controller/device commands are sent. Full HA lifecycle/live controller
testing is not claimed.

Run `python3 -m unittest discover -s tests -v` and
`python3 -m compileall -q custom_components`.

[Upstream PR #166](https://github.com/zachcheatham/ha-omada/pull/166) was closed in
favor of [PR #177](https://github.com/zachcheatham/ha-omada/pull/177). The replacement
uses a dedicated feature branch, separate from the fork's `dev` and Marketplace changes.

The upstream licensing ambiguity remains unchanged; no license is added here.
