Route Maker MUTCD Signs v0.1
A web-based highway route and guide sign generator inspired by classic route sign makers and JK Potatoes' layout. Built to run on GitHub Pages with client-side <canvas> template sprite slicing, Highway Gothic .ttf typography, dynamic shield width switching, and one-click PNG export.
Features
40 Control Panel Buttons organized into six functional groups:
1. Sign Background Colors (1–6): MUTCD Green, Motorist Service Blue, Recreation Brown, Warning Yellow, Regulatory White, and Construction Orange.
2. Border & Corner Styles (7–11): White border, Yellow border, Black border, Rounded corners, and Square corners.
3. Exit Tabs & Banners (12–17): Toggle top exit tab, EXIT ONLY banner, LEFT EXIT banner, TOLL banner, hide banner, and quick JCT hash preset.
4. Directional Arrows (18–25): Left (←), Up (↑), Right (→), Up-Left (↖), Up-Right (↗), Down-Left (↙), Down-Right (↘), and No Arrow.
5. Shield & Width Controls (26–32): Toggle shield visibility, add a second stacked shield, Auto width mode, Force Default width (1–2 digits), Force Wide width (3+ digits), Side-by-side layout toggle, and Clear Hash (#).
6. Highway Gothic TTF & Export (33–40): Switch between Series B, C, D, E, and F, toggle Line 3, clear destination text, and export the sign as a PNG.
Dynamic Shield Sizing: Automatically switches between default (1–2 digit) and wide (3+ digit) shield slices based on route number length, with manual override controls and a # Hash suffix/designation field (e.g., HISTORIC, BUS, JCT, 7A).
Sprite Sheet Slicing (<canvas>): Pulls cutouts from unsplit template sheets (template_1.png through template_4.png) via SHIELD_MAP grid coordinates, with clean fallback rendering if a template image is not yet uploaded.
Auto-Resizing Sign Board: Dynamically expands horizontally and vertically as text lines, shields, banners, or arrows are added.
Repository Structure
