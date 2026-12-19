# Connect 4

A simple local two-player Connect 4 game I built to practice React, TypeScript, and Vite.

<div align="center">
  <img src="https://github.com/user-attachments/assets/762b8e36-ca1f-4e5c-bfb8-d77bdb597cca" alt="Connect 4 dark theme" width="30%" />
  <img src="https://github.com/user-attachments/assets/2db27af8-a01e-437a-a5d1-29da394c4bfc" alt="Connect 4 light theme" width="30%" />
</div>

Play it here: [ninjashadowboy.github.io/Connect4WithReact](https://ninjashadowboy.github.io/Connect4WithReact/)

## How it works

Two players take turns dropping discs on the same device into an **8x8 grid** (slightly larger than the classic 6x7 board). First to connect four horizontally, vertically, or diagonally wins. When someone wins or the board fills up, the game resets automatically.

## Stack

React 18, TypeScript, Vite 6, plain CSS.

## Run it locally

You need Node.js 18+.

```bash
git clone https://github.com/NinjaShadowBoy/Connect4WithReact.git
cd Connect4WithReact
npm install
npm run dev       # opens on http://localhost:5173
```

Other scripts: `npm run build` (type-checks and builds into `dist/`), `npm run preview`, and `npm run lint`.
