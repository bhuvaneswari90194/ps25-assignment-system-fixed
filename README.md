# PS25: Online Assignment Submission & Grading System (React + Vite)

**Roles:** Teacher & Student • **CRUD:** upload, submit, grade, feedback • **State:** Context API + localStorage • **UI:** MUI • **Routing:** React Router • **Extras:** Dark mode, search/filter, grade chart (Recharts).

## How to run (VS Code)

1. Unzip this folder.
2. Open the folder in VS Code.
3. Ensure Node.js 18+ is installed (`node -v`).
4. Install dependencies:
   ```bash
   npm install
   ```
5. Start dev server:
   ```bash
   npm run dev
   ```
   Open the printed local URL (default http://localhost:3000).

## Build & Deploy

- Build production:
  ```bash
  npm run build
  npm run preview
  ```

- **Netlify/ Vercel/ GitHub Pages**: Deploy the `dist/` output or connect the repo and set build command to `npm run build` and output directory to `dist`.

## Features mapped to Rubric

- **Component Design & Structure**: Reusable components (`AssignmentForm`, `AssignmentList`, `SubmissionForm`, `SubmissionList`, `GradePanel`, `NavBar`), clean folders.
- **React Hooks**: `useState`, `useEffect`, `useMemo`, Context via `useReducer`; custom hook `useLocalStorage` included.
- **State Management**: Global state in Context (`AppContext.jsx`) with reducer; data persisted in localStorage.
- **Routing & Navigation**: `react-router-dom` with routes: `/`, `/assignments`, `/submissions`, `/grades`, `/analytics`; `NavBar` with `NavLink`.
- **API Integration**: No external API per requirement; file uploads are encoded to base64 using `FileReader` to simulate storage. `services/storage.js` encapsulates this.
- **Data Persistence**: All state saved to `localStorage` (`ps25_state`). Refresh-safe.
- **UI/UX Design**: Material UI theme, responsive layout, dark mode toggle, search/filter, counts.
- **Git & Deployment**: Project ready for Git. Example commands below.
- **Additional / Advanced**: Dark mode, analytics chart (grade distribution), search/filter, file download of uploaded submission.

## Git Suggested Flow

```bash
git init
git add .
git commit -m "PS25: initial working version (roles, CRUD, localStorage, MUI, charts)"
git branch -M main
git remote add origin https://github.com/your-username/ps25-assignment-system.git
git push -u origin main
```

## Notes

- Since there's no backend, uploaded files are stored in browser `localStorage` as data URLs. For large files this is not ideal, but fine for demo.
- "Authentication" is simulated via role switch in navbar. Replace with real auth later if needed.
