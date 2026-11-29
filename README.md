# HANHOEK (한획)

Browser-based **DXF / SVG / PDF** pen plotter controller & vector preparation web app for **FluidNC / GRBL** machines via Web Serial.

- **Web App**: https://youngseokcho.github.io/hanhoek/
- **Blog & Guides (Korean)**: https://hanhoek.tistory.com/

> **Desktop Browser Optimized (USB Web Serial)**  
> HANHOEK is designed and optimized for **PC desktop browsers (Chrome / Edge)**, as direct plotter control connects via USB Web Serial (`115200` baud).

## Supported Hardware & Controllers

- **Arduino UNO R3 + CNC Shield V3 + A4988 (GRBL)**: Affordable USB-connected setup (`115200` baud via Web Serial on PC Chrome/Edge).
- **ESP32 (FluidNC v3.9.9+)**: Supports both USB Web Serial in HANHOEK and FluidNC's built-in Wi-Fi web control (useful for wireless/mobile operation).

## Key Features

- **Direct Browser Control**: Connect to FluidNC (v3.9.9+) / GRBL pen plotters over USB Web Serial (`115200` baud) with no separate driver or desktop install.
- **CAD & Vector Cleanup**: Automatically detects and cleans duplicate lines, micro-fragments, stray entities, dimensions/arrows, and converts segmented polygons into smooth arcs (`G2`/`G3`) without distorting straight segments.
- **AutoCAD `.shx` & Korean Single-Stroke Fonts**: Supports AutoCAD `.shx` fonts (`romans`, `whgtxt.shx`, CP949) and includes a built-in Korean single-stroke handwriting font (**한획 손글씨 단선**, 11,172 Hangul syllables) for PDF/text plotting without double outlines.
- **Stroke Ordering & Estimation**: Path optimization with stroke-order preservation, paper size presets, real-time drawing length, pen-down count, and estimated plot time.

## Repository Structure

```text
.
├── index.html            # Standalone PWA application (UI, DXF/SVG/PDF parsers, G-code sender)
├── manifest.webmanifest  # PWA manifest
├── sw.js                 # Service worker for offline/desktop shortcut support
├── robots.txt            # Search crawler rules
├── icon-192.png          # App icon (192x192)
└── icon-512.png          # App icon (512x512)
```

## Contact & Inquiries

- **Email**: `nkcfcnc@naver.com`
- **GitHub Issues**: [Open an issue](https://github.com/youngseokcho/hanhoek/issues)
- **Blog**: [hanhoek.tistory.com](https://hanhoek.tistory.com/)

## License & Notice

© 2026 **Jo Youngseok (조영석 · 한획)**.  
Attribution is required. Unauthorized redistribution, commercial use, or repackaging of this application is prohibited.

- Font notice: **한획 손글씨 단선** is a modified derivative of *Nanum Hand Garamyeonkkot* (나눔손글씨 가람연꽃), and the font data itself is licensed under the **SIL Open Font License 1.1**.
