[README.md](https://github.com/user-attachments/files/35926429/README.md)
# RawCast Starter (Minimal)
This is a starter mono-repo prepared for you. It contains placeholders for:
- `apps/web` (simple static site)
- `apps/mobile` (Flutter placeholder)
- `apps/desktop` (Tauri placeholder)
- `.vscode` settings and Arabic snippets


## How to use
1. Unzip the archive and open the folder in **VS Code**: `File -> Open Folder` -> choose this folder.
2. Install required tools (if you want to fully run each part):
   - **Node.js (LTS)** for web & desktop: https://nodejs.org/
   - **Flutter SDK** for mobile: https://flutter.dev/
   - **Rust & Tauri prerequisites** if you want to build the desktop app: https://tauri.app/
   - **Git** if you want to connect to GitHub: https://git-scm.com/
3. To run the web placeholder:
   - Open terminal in VS Code, then:
     ```
     cd apps/web
     # if you have Node.js, you can run:
     npm install
     npm run dev
     # or simply open index.html in your browser for the static view
     ```
4. Mobile placeholder:
   ```
   cd apps/mobile
   # this is a Flutter placeholder. If Flutter is installed:
   flutter pub get
   flutter run
   ```
5. Desktop placeholder (Tauri):
   ```
   cd apps/desktop
   npm install
   npm run tauri:dev
   ```


## Notes
- This starter project is intentionally minimal and safe so you can open it immediately in VS Code.
- Use **Copilot Chat** inside VS Code to help expand these placeholders into real features.
- If you want, I can next populate the web app with pages mirroring the dashboard you liked, and wire a basic backend sync flow.
