# Third-party notices

## ha_suptronics_ups_x120x

This integration is an adaptation of **ha_suptronics_ups_x120x** for the Geekworm X728.

- Source: https://github.com/soukal24/ha_suptronics_ups_x120x
- Copyright (c) 2024 soukal24
- License: MIT (the full text is in [LICENSE](LICENSE))

Changes for the X728: integration domain, device and display names, the power-loss
and charge-control GPIO logic levels, and the platform name used by the dashboard card.

## Suptronics X120X UPS integration (via ha_suptronics_ups_x120x)

ha_suptronics_ups_x120x version 3.0 was reworked using the following project as a
reference. The coordinator design, the charge window with hysteresis, the safety rules
for automatic shutdown, the Lovelace resource registration and the dashboard card are
derived from it.

- Source: https://github.com/mesgas/Suptronics-X120x-homeassistant
- Copyright (c) 2026 mesgas
- License: MIT

```
MIT License

Copyright (c) 2026 mesgas

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
