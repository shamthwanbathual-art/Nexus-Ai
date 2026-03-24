# Nexus Studio - Pro 3D Game Engine & Full-Stack IDE

Nexus Studio is a high-performance, web-based integrated development environment (IDE) for game developers. It features a Godot-inspired workflow with a real-time 3D physics engine, visual scripting, and multi-user networking.

## 🚀 Pro Features

- **Full-Stack Architecture**: Express.js backend with Vite middleware integration.
- **Real-Time Networking**: Socket.io implementation for multi-user player synchronization.
- **3D Physics Engine**: Powered by `cannon-es`. Real-world gravity, collisions, and impulses.
- **Pro Rendering**: Post-processing stack (Bloom, SSAO, Vignette, Noise) via `@react-three/postprocessing`.
- **Audio Engine**: Spatial audio and SFX management using `Howler.js`.
- **Input System**: WASD + Space keyboard controls for physics-based movement.
- **Visual Scripting**: Advanced node-based logic (Variable, FunctionCall, Comment nodes).
- **AI Integration**: Built-in Nexus AI for code, image, and video generation.

## 📦 Key Files

- `server.ts`: The full-stack entry point (Express + Socket.io + Vite).
- `src/App.tsx`: The main React application and 3D Engine UI.
- `package.json`: Project dependencies and scripts.
- `src/firebase.ts`: Authentication and database configuration.
- `src/services/aiService.ts`: Gemini AI integration.

## 🛠️ Installation

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher recommended)
- npm (comes with Node.js)

### Setup

1. **Download/Clone** the project files into a directory.
2. **Open Terminal** in that directory.
3. **Install Dependencies**:

```bash
npm install
```

### Running the App

To start the full-stack development server (Backend + Frontend):

```bash
npm run dev
```

The application will be accessible at `http://localhost:3000`.

### Building for Production

1. **Build the Frontend**:
```bash
npm run build
```

2. **Start the Production Server**:
```bash
NODE_ENV=production npm start
```

## 🎮 Controls

- **W / A / S / D**: Move Player Cube.
- **SPACE**: Jump (Physics Impulse + SFX).
- **Mouse Left**: Rotate Camera.
- **Mouse Right**: Pan Camera.
- **Scroll**: Zoom.

---

Developed with Nexus Studio. The Unstoppable Engine.
