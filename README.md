# Taranmos — Todo Planner (Electron + React)

This is a starter desktop app built with Electron + Vite + React.
It includes:
- Beautiful UI with country landscape themes
- Per-task timers and a weekly planner
- Placeholder Google Calendar integration helpers
- GitHub Actions workflow to build a Windows `.exe` using electron-builder

## Quick start (developer)

1. Extract this ZIP.
2. Install Node.js 18+.
3. Open a terminal in the project folder and run:
   ```bash
   npm install
   npm run dev
   ```
4. The app should open in an Electron window.

## Build on GitHub Actions (produce .exe)

1. Push the project files to a GitHub repository (do **not** upload the ZIP itself).
2. Ensure the repository's main branch is `main` (or edit the workflow accordingly).
3. In GitHub, go to **Actions**, choose **Build Windows EXE**, and run the workflow.
4. Download the build artifacts from the workflow run (artifact name: `taranmos-windows`).

## Notes
- Replace `src/googleAuth.js` CLIENT_ID with your Google OAuth client ID to enable calendar sync.
- For production token storage use `keytar` instead of the simple in-memory token store included here.
- The icon included is a starter image; replace `public/assets/icon.ico` with a proper .ico for final builds.
