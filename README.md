# Abhigyan Padhi — Portfolio Website

**Live Website:** [https://abhigyan-padhi-portfolio.web.app/](https://abhigyan-padhi-portfolio.web.app/)

Interactive 3D portfolio website for **Abhigyan Padhi**, an Embedded & Robotics Engineer and Creative Developer. Built with React, TypeScript, Three.js (`@react-three/fiber`), GSAP, Framer Motion, and Tailwind CSS.

## ✨ Features

- **Interactive 3D Robot Hero (`RobotHero`)**: Procedural 3D robot built with React Three Fiber and Three.js featuring pointer-tracking head and body kinematics, blinking neon-cyan eyes, a heart-eye reaction on click, a custom Fresnel glass capsule shader, and studio contact shadows.
- **Glassmorphic Antenna Navbar**: Sticky navigation bar with spring-animated hover indicators (`framer-motion`) and direct navigation into the card stack (`TECH SKILLS`, `PROJECTS`, `CONTACT`).
- **Interactive Technical Dossier (`CardSwapSection`)**: Responsive GSAP-powered 3D card stack that cycles automatically (pauses on hover) or brings any clicked card to the front:
  - **Tech Skills**: Hardware & Embedded (`ESP32`, `Arduino`, `Raspberry Pi`, `Embedded C/C++`, `I2C`, `SPI`, `UART`), PCB & CAD (`KiCad`, `Fusion 360`, `EasyEDA`), Computer Vision (`OpenCV`, `MediaPipe`), Development (`React`, `Next.js`, `TypeScript`, `Firebase`, `PlatformIO`), and Simulation (`TinkerCAD`, `Wokwi`, `LTspice`, `Proteus`).
  - **Projects**:
    - **TARS** — ESP32 & Raspberry Pi Zero 2W AI companion desktop robot with OLED animations, camera integration, and servo-driven expressions.
    - **SOS Bracelet** — Wearable emergency women's safety device developed for Samsung Solve for Tomorrow 2026.
    - **ROCKY (Project Hail Mary)** — 2-DOF quadruped robot designed for affordable legged locomotion.
    - **XY Plotter / CNC Machine** — Arduino-based CNC plotter using GRBL, CNC Shield V3, and NEMA17 stepper motors.
    - **Hand Gesture Virtual Board** — Real-time hand-tracking drawing application built with OpenCV and MediaPipe.
  - **Achievements**:
    - **Samsung Solve for Tomorrow 2026** — Developed the SOS Bracelet wearable safety solution.
    - **Vibe2Vision International Hackathon** — Top 13 Finalist with SafeSphere.
    - **RESONANCE – Model Testing Competition** — 3rd Place for engineering model design and testing.
- **Loading Screen & ClickSpark**: Animated marquee preloader (`BUILDING INTELLIGENT ROBOTS`) and a global canvas-based cyan click-spark effect.

## 🛠️ Tech Stack

- **Framework & Language**: React 18, TypeScript, Vite
- **3D & Shaders**: Three.js, `@react-three/fiber`, `@react-three/drei`, custom GLSL Fresnel shader
- **Animation & UI**: GSAP, Framer Motion, Tailwind CSS v4, React Icons, React Fast Marquee
- **Deployment**: Firebase Hosting (`firebase.json`)

## 📂 Project Structure

```text
├── public/                 # Static assets (character image, paper texture, models, Draco decoder)
├── src/
│   ├── assets/             # Bundled visual assets
│   ├── components/
│   │   ├── ui/             # RobotHero, CardSwap, ClickSpark UI components
│   │   ├── styles/         # Component stylesheets
│   │   ├── CardSwapSection.tsx
│   │   ├── Contact.tsx
│   │   ├── Landing.tsx
│   │   ├── Loading.tsx
│   │   └── MainContainer.tsx
│   ├── context/            # LoadingProvider context
│   ├── App.tsx
│   └── main.tsx
├── firebase.json           # Firebase Hosting rewrite & public directory config
├── index.html
├── package.json
└── vite.config.ts
```

## 🚀 Getting Started

### Prerequisites

- Node.js (v18+ recommended)
- npm

### Local Development

```bash
# Install dependencies
npm install

# Start the development server
npm run dev
```

### Production Build & Preview

```bash
# Type-check and build for production
npm run build

# Preview the production build locally
npm run preview
```

### Linting

```bash
npm run lint
```

## 📬 Contact

- **Website**: [abhigyan-padhi-portfolio.web.app](https://abhigyan-padhi-portfolio.web.app/)
- **Email**: [abhigyanpadhi914@gmail.com](mailto:abhigyanpadhi914@gmail.com)
- **GitHub**: [abhigyanpadhi914-create](https://github.com/abhigyanpadhi914-create)
- **LinkedIn**: [Abhigyan Padhi](https://www.linkedin.com/in/abhigyan-padhi-75a340386)
- **Instagram**: [@_abhi.execrashed](https://www.instagram.com/_abhi.execrashed?igsh=MWdqd3d4enhrN2N1eg==)
