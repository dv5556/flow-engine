# The Flow Engine — Visual Prototype Memory Archive (`01` → `09`)

Chronological visual history of **The Flow Engine** organized hierarchically:
- **Major Folders (`01_...` – `09_...`)**: Distinct visual design aesthetics & architectural eras.
- **Minor Subfolders (`NN.1_...`, `NN.2_...` inside the parent Major folder)**: Nuances, typography tweaks, modal material refinements, and bugfixes within that Major design era — preserving every screenshot cleanly without top-level clutter.

> **Workflow Rule (Before & After UI Changes):**
> ```powershell
> # Minor tweak (nests as NN.M inside the latest Major folder):
> python prototypes/capture_prototype.py "minor_change_label"
>
> # Major redesign (creates a new top-level Major folder NN+1):
> python prototypes/capture_prototype.py --major "new_design_era"
> ```

---

## Major Design Eras & Nested Minor Milestones

| # | Prototype Folder & Overview Image | Era, Visual Architecture & Nested Minor Snapshots |
| :--- | :--- | :--- |
| **01** | `01_black_spotify_tracker_tk/`<br>`01_black_spotify_tracker.png` | **Original Pitch-Black Spotify Tracker (Oct 4, 2026)** — CustomTkinter `#000000` / `#121212` dark player with neon `#1ED760` green buttons and playlist cards (`accountability_tracker.py`). |
| **02** | `02_black_three_column_suite_tk/`<br>`02_black_three_column_suite.png` | **Pitch-Black 3-Column Suite (Oct 4, 2026)** — Dark CustomTkinter 3-column layout with `TopNavigationOmnibar`, `LibrarySidebar`, rotating 45-RPM vinyl canvas, and waveform scrubber (`ui_views.py`). |
| **03** | `03_black_generative_flow_pyqt/`<br>`03_black_generative_flow_pyqt.png` | **Pitch-Black PyQt6 Generative Magnetic Flow Field (Oct 10, 2026)** — Early PyQt6 migration featuring 60-FPS Perlin/Lissajous glowing particle streamlines on `#090A0F` void black (`generative_canvas.py`). |
| **04** | `04_warm_linen_grainy_2tab/`<br>`04_warm_linen_grainy_2tab.png` | **First Warm Linen Redesign — 2-Tab `[Focus \| Ledger]` (Nov 1–10, 2026)** — Transition away from black UI to `#F6F4EE` linen + Bauhaus focus dial, pre-4K grainy background texture, and inline Sprint Queue on the Focus page. |
| **05** | `05_4k_smooth_silk_2tab/`<br>`05_4k_smooth_silk_2tab.png` | **4K Gossamer Champagne-Silk Canvas Upgrade (Nov 10, 2026)** — Upgraded background and corner filigree to 4K High-DPI `QImage` area-averaged rendering, eliminating bilinear downscaling grain. |
| **06** | `06_three_tab_plan_split/`<br>`06_three_tab_plan_split.png` | **Minimalist 3-Tab `[Focus \| Plan \| Ledger]` Split (Nov 10 – Dec 13, 2026)** — Moved sprint planning into a dedicated `Plan` tab. Includes the recognized live final screenshots (`06_focus_final.png`, `06_plan_final.png`, `06_ledger_final.png`) alongside early offscreen drafts in `06.0_offscreen_draft/`. |
| **07** | `07_opaque_glass_rounded_sans_pink_badges/`<br>`07_opaque_glass_rounded_sans_pink_badges.png` | **First Liquid Glass Pass & Rounded Sans (Dec 13, 2026)** — First `LiquidGlassCard` implementation with high opacity (`tint_alpha=186–238`), bold rounded sans (`Nunito` / `Century Gothic`), double-boxed Focus `OBJECTIVE`, and pinkish `#01 • 25m` badges. |
| **08** | `08_editorial_translucent_liquid_glass/`<br>`08_editorial_translucent_liquid_glass.png` | **Editorial Serif & Translucent Optical Liquid Glass (Dec 13, 2026)** — Sheer translucent Liquid Glass cards, `ACTIVE FOCUS` bar, `01 \| 90m` Plan rows, `&&`-fixed `≡` menu, and zero-clipping Ledger.<br>• `08.1_before_date_popup_and_reflection_bar_fix/` — Pre-fix baseline.<br>• `08.2_fixed_date_dropdown_and_reflection_bar/` — Solid `_EditorialDateCombo` & clean reflection bar.<br>• `08.3_before_vibrant_terracotta_pass/` — Pre-vibrant-terracotta snapshot. |
| **09** | `09_vibrant_siena_chronometer_editorial/`<br>`09_vibrant_siena_chronometer_editorial.png` | **Vibrant Siena Terracotta `#E04F2E`, Georgia Editorial, 60-Tick Swiss Chronometer Dial & Champagne Optical Glass Sheen Modals (Dec 13–14, 2026)** — Restored vibrant `#E04F2E` top tab portal outline, sculpted Georgia `"Time in flow."` lockup, locked-cell unslashed numerals (`Segoe UI Variable Display`), smooth Gaussian in-canvas frosted glass, and dedicated **Champagne Optical Glass Sheen** (`assets/texture_liquid_glass.jpg`) on Focus Analytics, Day Celebration, Sprint Debrief, Reflections Journal, Focus Shield Settings, Popovers, and Mini-HUD (keeping silk waves strictly exclusive to the main workspace canvas).<br>• `09.1_vibrant_terracotta_pre_gaussian/` — Initial vibrant `#E04F2E` pass.<br>• `09.2_vibrant_terracotta_silk_modals/` — `#E04F2E` + Georgia lockup with silk modals.<br>• `09.3_smooth_gaussian_optical_glass/` — Full-res Pillow Gaussian blur glass.<br>• `09.4_alabaster_letterpress_astrolabe_modals/` — Alabaster modal experiment (compared against Champagne Optical Glass).<br>• `09.5_before_champagne_optical_glass_modals/` — Pre-unification snapshot before switching modals to Champagne Optical Glass Sheen.<br>• `09.6_champagne_optical_glass_modals/` — Final Champagne Optical Glass Sheen across Analytics, Celebrate, Debrief, Reflections Journal, Focus Shield, and Mini-HUD.<br>• `09.7_fixed_popup_texture_and_dwm_borders/` — Suppressed Windows 11 DWM outer frame/border around translucent dialogs (`DWMWCP_DONOTROUND` + `DWMWA_COLOR_NONE`) and adjusted popup rendering.<br>• `09.8_alabaster_popups_clean_focus_header/` — Restored honed alabaster stone-paper (`texture_modal_alabaster.jpg`) across compact popups (`CustomSliderPopup`, `SoundscapePopover`, `hud_window.py` fallback), removed page eyebrow lines, and removed the orange focus underline under the `ACTIVE FOCUS` text input.<br>• `09.9_public_release_v3_5/` — Final `v3.5.0` public release captures with stress-tested UI/shortcut fixes, default minimalist silhouette avatars throughout main header and modals, and zero desktop-border artifacts. |
