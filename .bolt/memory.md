# Project memory

## Product intent & audience

- **TerraView** is a Turkish-language Expo wallpaper app focused on discovering and viewing earth, nature, city, and landscape imagery.
- Main areas: **Keşfet**, **Kategoriler**, **Favoriler**, and **Yönetim**.
- Existing flows: search, city/category filtering, wallpaper detail viewing, database-backed wallpapers, locally stored favorites, and setting wallpapers on Android with size-based cropping (Telefon 9:16, Kare 1:1, Geniş 16:9, Orijinal).
- Primary audience is Turkish-speaking mobile users.

## Brand personality & voice

- All UI and user-facing copy stays in Turkish.
- Identity is tied to natural, geographic, and landscape imagery; tone is polished, practical, visually premium.

## Visual design & UX direction

- Mobile-first tab navigation for the four primary areas.
- Image-first hierarchy with prominent search, filters, and touch-friendly controls.
- Detail/confirm interactions use focused viewer/modal-style screens (e.g., the new crop-preview modal with "Vazgeç" / "Duvar Kağıdı Yap" actions).
- Multi-step actions (like setting a wallpaper) should show a preview + explicit confirmation step before applying.
- Keep responsive behavior across common Expo mobile sizes; accessible contrast and readable Turkish labels.
- Prefer existing lightweight reusable components over a new UI system.

## Decisions, constraints & rationale

- Platform is **Expo/React Native**; JSX, hooks, Tailwind-compatible styling, Lucide icons, `@/` alias to `src/` — maintain these conventions.
- Dependency fix: `react-dom` aligned to React **19.2.3**, lockfile regenerated; `npm ci`, type checks, and web build pass.
- Android wallpaper setting uses the Android wallpaper window; a new permission was added, so first-time setup/rebuild on device is required.
- Blank-preview bug in the size-selection crop flow was fixed by rendering a cropped preview per selected aspect ratio plus a confirmation step before applying.
- Android build verification still unavailable in current environment; real device build remains final external check.
- Admin area (Yönetim) has no authentication — wallpaper mutations publicly accessible; must be addressed before production.
- Main screen is very large; avoid increasing coupling, extract reusable sections when practical.
- Wallpapers are database-backed; favorites are device-local — preserve that separation.

## Open questions & assumptions

- Confirm the Android device build and wallpaper-apply flow work end-to-end after the permission addition.
- Determine the intended auth model for Yönetim.
- Decide when to split the large main screen into focused components.
- No further feature/bug selected beyond recent fixes.