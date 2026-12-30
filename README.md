# Interactive Periodic Table 🧪

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-000000?style=for-the-badge&logo=shadcnui&logoColor=white)
![React Router](https://img.shields.io/badge/React%20Router-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

**🌐 Live Demo: [https://periodic-table-eight-swart.vercel.app/](https://periodic-table-eight-swart.vercel.app/)**

A comprehensive interactive periodic table application with detailed element information and dark/light mode support. Explore the elements like never before!

## ✨ Features

-   **Complete Periodic Table**: Interactive display of all 118 elements with color-coding by category 🎨.
-   **Detailed Element Information**: Discover properties, earthly items, and common uses for each element 📖.
-   **Dark/Light Mode**: Toggle between dark 🌙 and light ☀️ themes with system preference detection.

## 📸 Screenshots

### Periodic Table View
![Periodic Table View](periodic.png)

## 🚀 Setup Instructions

### Prerequisites

-   Node.js (v16 or higher) 🟢
-   npm or yarn 🧶

### Installation

1.  Download and extract the project zip file 📁.
2.  Navigate to the project directory:
    ```bash
    cd periodic-table-ai/periodic-table-ai
    ```
3.  Install dependencies:
    ```bash
    npm install
    ```
    or with yarn:
    ```bash
    yarn install
    ```

### Running the Application

1.  Start the development server:
    ```bash
    npm run dev
    ```
    or with yarn:
    ```bash
    yarn dev
    ```
2.  Open your browser and navigate to:
    ```
    http://localhost:5173
    ```

### Building for Production 🏗️

To create a production build:

```bash
npm run build
```


The build files will be in the dist directory and can be served using any static file server.

## 💡 Using the Application

### Navigating the Periodic Table
- The main page displays the complete periodic table with all 118 elements.
- Elements are color-coded by category (metals, non-metals, noble gases, etc.).
- Click on any element to view detailed information.

### Element Details
Each element page shows comprehensive properties including:
- Atomic mass, category, group, period
- Electron configuration, density, melting/boiling points
- Earthly items and their uses

### Theme Toggle
- Click the sun/moon icon ☀️/🌙 in the top-right corner to switch between light and dark modes.
- The application automatically detects your system preference on first load.

## 🛠️ Technical Details
- Built with React, TypeScript, and Vite ⚛️
- Styled with Tailwind CSS and shadcn/ui components ✨
- Uses React Router for navigation 🗺️
- Local storage for theme preference persistence.

## 📝 Notes
- The application runs entirely in the browser with no backend requirements.
