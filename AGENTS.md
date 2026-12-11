# Project notes

freecode reads this file before every change. Add anything it should always remember about this project.

- **Course**: `2026 YR 4 - TIL Program for Women English (Group 2023)` (664 eMahad BigBlueButton recordings: 297 in Term A, 367 in Term B).
- **Branding**: `في سبيل الله` (Amiri Arabic font, `dir="rtl"`, no harakat). Dual-theme UI: Dark Mode (deep-purple glassmorphism) and Light Mode (`data-theme="light"`, scholarly editorial, zero purple).
- **Navigation**: 2 big term tabs (`Term A`, `Term B`) in `#termTabs` + 12 subtopics per term in `#subjectTabs` (`Bukhari Awwal`, `Bukhari Awwal-E`, `Bukhari Thani`, `Muslim Shareef`, `Muslim Shareef-E`, `Tirmidhi Awwal-A`, `Tirmidhi Awwal-B`, `Tirmidhi Awwal-E`, `Tirmidhi Thani`, `Tirmidhi Thani-E`, `Sunan Abi Dawood`, `Sunan Abi Dawood-E`).
- **Target GitHub Repo**: `https://github.com/setupmyhp-del/Ruq-Class-recs`
- **Target Cloudflare Pages Project**: `ruq-class-recs` (separate from `mahad-course-player`, uses Workers AI binding `AI`, 100% free tier).
- **Auto-Sync**: `.github/workflows/sync-recordings.yml` runs `scripts/sync-emahad.mjs` across all 24 Term A & Term B eMahad class pages (`cmid` and `bn` IDs preconfigured).
