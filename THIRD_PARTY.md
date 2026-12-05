# Third-party components

This project is licensed under the MIT License (see [LICENSE](LICENSE)).
It reimplements the Zoom G-series file/patch protocol and includes small
amounts of code and data derived from the projects below. All three are
MIT-licensed, so their code and data may be redistributed under the same
terms; this file records the provenance so the original copyright notices
stay attached.

## mungewell/zoom-zt2 — MIT

- Repo: <https://github.com/mungewell/zoom-zt2>
- Copyright (c) 2019 mungewell

Used here:

- **Verbatim test fixtures** (the MIT license requires the copyright and
  permission notice to remain with copies of these files). The required
  notice is co-located with them in
  [`test/fixtures/NOTICE`](test/fixtures/NOTICE) so it stays attached even
  if someone extracts just those files:
  - `test/fixtures/EMPTY.ZT2` — from `EMPTY.ZT2` at the repo root
  - `test/fixtures/G1_everything.zt2` — from `scripts/G1_everything.zt2`
  - `test/fixtures/G3_G5_everything.zt2` — from `scripts/G3_G5_everything.zt2`

  (The remaining fixtures — `SYNTH_v1.ZPTC`, `SYNTH_v2.ZPTC`,
  `SYNTH_expected.json` — are original to this repository, not
  third-party.)
- **A faithful port of `pack()`** (7-bit "high-bit-byte" packing) appears in
  `test/protocol_test.js` (the `mwPack` reference used to validate
  `zoom_protocol.js`'s `pack7`), and the same algorithm — independently
  implemented, with mungewell's behavior as the reference — is in
  `web/zoom_protocol.js` (`pack7`/`unpack7`, `checksum5`) and the Python
  tools under `tools/` (e.g. `g3xn_raw.py`, `g3xn_upload.py`).
- The SysEx command set documented throughout (`60 25`/`60 26` list,
  `60 20` open, `60 22` read, `60 23` write, `60 21` close, `60 24`
  create/delete, `60 29` disk usage, `60 09` term) is the file-protocol
  command set implemented by `zoomzt2.py`.

MIT License, Copyright (c) 2019 mungewell:

> Permission is hereby granted, free of charge, to any person obtaining a
> copy of this software and associated documentation files (the
> "Software"), to deal in the Software without restriction, including
> without limitation the rights to use, copy, modify, merge, publish,
> distribute, sublicense, and/or sell copies of the Software, and to
> permit persons to whom the Software is furnished to do so, subject to the
> following conditions:
>
> The above copyright notice and this permission notice shall be included
> in all copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
> OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
> MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
> IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY
> CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT
> OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR
> THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## cwoodard1121/zoom-g3xn-agent-skill — MIT

- Repo: <https://github.com/cwoodard1121/zoom-g3xn-agent-skill>
- Copyright (c) 2026 cwoodard1121

Used here as a **protocol reference only** (no code copied): the G3Xn-
verified SysEx behavior (fw 2.20) referenced in `web/zoom_protocol.js`,
`tools/g3xn_raw.py`, `tools/g3xn_inspect.py`, and the notes.

MIT License, Copyright (c) 2026 cwoodard1121 (same terms as above).

## Runtime dependencies of the Python tools (not vendored)

The scripts under `tools/` run against optional third-party libraries that
are **not** included in this repository. If you use those tools, you are
also using these projects under their own licenses:

- `rtmidi` (Python bindings for RtMidi) — used by `tools/test_rtmidi*.py`
- `python-rtmidi` / `alsa` MIDI devices — used by the raw-device clients
- `playwright` — used by `webmidi_probe.cjs`

## Zoom Corporation

The SysEx protocol spoken here (manufacturer ID 0x52, Zoom G-series) is
Zoom's own; this project is an independent, clean-room reimplementation of
the protocol. No Zoom code is included. Zoom, G3Xn, and related names are
trademarks of Zoom Corporation.