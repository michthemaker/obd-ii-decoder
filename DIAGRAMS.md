Scope: a small UDS client in Silk, layered on your SocketCAN code.

- **Transport:** ISO-TP (ISO 15765-2) framing over the `can_frame`s you already read/write — single frames first, segmented frames later if needed.
- **Session control:** `0x10` (DiagnosticSessionControl), e.g. request extended session `0x03`.
- **Read data:** `0x22` (ReadDataByIdentifier) with a DID, e.g. VIN (`0xF190` is a common one).
- **SecurityAccess:** `0x27` requestSeed (sub-function `0x01`), which gets you a seed back — stop there, since you can't compute the key.
- **ECUReset:** `0x11`, for completeness, testable on a sim ECU.

Build order:

1. Minimal ISO-TP send/receive (single-frame only, payload ≤ 7 bytes) on top of your raw CAN read/write.
2. A fake ECU script or small Silk responder on `vcan0` so you can test session control and DID reads without hardware.
3. Wire up the UDS request/response byte layouts (service ID, sub-function, data).

Want to start with the ISO-TP single-frame send/receive, or the UDS request structs first?
