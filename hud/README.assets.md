# Klient HUD asset pack

Original mobile-first dark emerald visual system for an Android Minecraft Java launcher.

## Added assets
- `screens/`: mods, loading, version library and account portrait concepts (432 × 936 dp).
- `components/`: primary button, progress bar, version card and mod row.
- `branding/`: Klient wordmark and voxel-style default avatar.
- `navigation/`: standalone bottom navigation component.
- `backgrounds/`: forest dusk scene and pixel texture.
- `loading/`: spinner and download status component.

All SVGs use inline vector paths and system-safe Arial fallback; no remote assets, scripts or external font dependencies. Screen files are visual references, not functional Android screens. Connect controls to the app's actual navigation, installation, account and settings logic separately. Existing assets were preserved and not overwritten.
