# Module 6 Week 3 Day 1 Homework — React-Redux Theme App (`theme-app`)

**Student Name:** Migo Sea  
**Student GitHub:** [https://github.com/MigoSea](https://github.com/MigoSea)  
**Repository:** [m6-w3-d1-homework](https://github.com/MigoSea/m6-w3-d1-homework)  
**Course:** Full Stack Web Development (WEB503 / WEB803) — Westcliff University  
**Submission:** GAP Week 7 Day 1 Homework  

---

## 📌 Homework Overview
This project builds a theme-switching **React + Redux + Styled Components + Styled Theming** application (`theme-app`) allowing users to toggle between **Light Theme** (default) and **Dark Theme** using a checkbox backed by global Redux state.

---

## 📂 Project Structure
```text
m6-w3-d1-homework/
│
├── theme-app/
│   ├── public/
│   │   └── index.html                # HTML root template
│   ├── src/
│   │   ├── redux/
│   │   │   ├── actions.js            # TOGGLE_DARKTHEME action type & creator
│   │   │   ├── reducers.js           # preferences reducer & combineReducers
│   │   │   └── store.js              # Redux store configured with rootReducer
│   │   ├── App.css                   # Custom typography & toggle alignment
│   │   ├── App.js                    # Styled Container, SwitchTheme & Providers
│   │   ├── DarkThemeProvider.js      # Reads Redux state to supply styled-components ThemeProvider
│   │   ├── DarkThemeToggle.js        # Checkbox dispatching TOGGLE_DARKTHEME
│   │   └── index.js                  # Root render
│   └── package.json                  # Dependencies: styled-components, styled-theming, redux, react-redux
│
├── screenshots/                      # Multi-portion verification screenshots
│   ├── 01_terminal_npm_start.png
│   ├── 02_vscode_redux_reducers.png
│   ├── 03_vscode_dark_theme_provider.png
│   ├── 04_vscode_dark_theme_toggle.png
│   ├── 05_vscode_app_js_part1.png
│   ├── 06_vscode_app_js_part2.png
│   ├── 07_vscode_app_css.png
│   ├── 08_browser_light_theme.png
│   └── 09_browser_dark_theme.png
│
├── .gitignore
└── README.md
```

---

## ⚙️ How It Works
1. **Redux Layer (`src/redux/`):**
   - `preferences` defaults to `{ darkThemeEnabled: false }`.
   - Ticking `"Use Dark Theme"` dispatches `TOGGLE_DARKTHEME`, toggling `darkThemeEnabled` immutably.
2. **Theme Bridging (`DarkThemeProvider.js`):**
   - Uses `useSelector` to read `state.preferences.darkThemeEnabled` and supplies `theme={{ theme: darkThemeEnabled ? "dark" : "light" }}` to `<ThemeProvider>`.
3. **Styled Components (`App.js`):**
   - `theme1` (`#fff` / `#2d2d2d`) and `theme2` (`#000` / `#fff`) dynamically invert colors across `<SwitchTheme>` and `<Container>`.

---

## 🚀 Setup & Running Locally

```bash
cd theme-app
npm install
npm start
```

---

## 📸 Visual Verification Screenshots

| Portion # | File Name | Description |
|:---|:---|:---|
| **Portion 1** | ![Terminal](screenshots/01_terminal_npm_start.png) | Terminal: Installing dependencies & running `npm start` |
| **Portion 2** | ![Reducers](screenshots/02_vscode_redux_reducers.png) | VS Code: `src/redux/reducers.js` (`TOGGLE_DARKTHEME`) |
| **Portion 3** | ![DarkThemeProvider](screenshots/03_vscode_dark_theme_provider.png) | VS Code: `src/DarkThemeProvider.js` connecting Redux to `ThemeProvider` |
| **Portion 4** | ![DarkThemeToggle](screenshots/04_vscode_dark_theme_toggle.png) | VS Code: `src/DarkThemeToggle.js` dispatching toggle action |
| **Portion 5** | ![App.js Part 1](screenshots/05_vscode_app_js_part1.png) | VS Code: `src/App.js` `styled-theming` tokens & `Container` |
| **Portion 6** | ![App.js Part 2](screenshots/06_vscode_app_js_part2.png) | VS Code: `src/App.js` `SwitchTheme` & Provider tree |
| **Portion 7** | ![App.css](screenshots/07_vscode_app_css.png) | VS Code: `src/App.css` custom styling |
| **Portion 8** | ![Light Theme](screenshots/08_browser_light_theme.png) | Browser UI: Default Light Theme (`Use Dark Theme` unchecked) |
| **Portion 9** | ![Dark Theme](screenshots/09_browser_dark_theme.png) | Browser UI: Active Dark Theme (`Use Dark Theme` checked) |
