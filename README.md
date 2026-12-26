<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Mohammad Huzaifa — 3D Interactive Architect Core</title>

  <!-- Google Fonts: Inter & JetBrains Mono for crisp technical typography -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;600;700&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Three.js r128 for 3D WebGL rendering -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>

  <!-- Tone.js for procedural sci-fi UI audio feedback (no external audio URLs) -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.js"></script>

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
          },
        },
      },
    };
  </script>

  <style>
    /* Base reset and full-bleed canvas layout */
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background-color: #050811;
      color: #f8fafc;
      user-select: none;
      -webkit-user-select: none;
      touch-action: none;
    }

    canvas#scene-canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      display: block;
      cursor: grab;
    }

    canvas#scene-canvas:active {
      cursor: grabbing;
    }

    /* Subtle animated scanline / vignette overlay for cinematic depth */
    .vignette-overlay {
      background: radial-gradient(circle at center, transparent 48%, rgba(3, 6, 15, 0.72) 100%);
      pointer-events: none;
    }

    /* Glassmorphic HUD panels */
    .hud-glass {
      background: rgba(9, 14, 28, 0.62);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border: 1px solid rgba(56, 189, 248, 0.22);
      box-shadow: 0 12px 35px rgba(0, 0, 0, 0.45), inset 0 1px 0 rgba(255, 255, 255, 0.06);
    }

    /* Dynamic glowing pulse ring */
    @keyframes pulseGlow {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.45; transform: scale(1.25); }
    }
    .pulse-dot {
      animation: pulseGlow 2.2s ease-in-out infinite;
    }

    /* Custom subtle scrollbar for modal/inspector if needed */
    ::-webkit-scrollbar {
      width: 4px;
      height: 4px;
    }
    ::-webkit-scrollbar-thumb {
      background: rgba(56, 189, 248, 0.35);
      border-radius: 9999px;
    }
  </style>
</head>
<body class="font-sans antialiased">

  <!-- Fullscreen WebGL 3D Canvas -->
  <canvas id="scene-canvas" aria-label="Interactive 3D Portfolio Scene"></canvas>

  <!-- Subtle cinematic edge vignette -->
  <div class="fixed inset-0 vignette-overlay z-10"></div>

  <!-- WebGL Fallback Message Box (only shown if WebGL fails to initialize) -->
  <div id="webgl-error" class="hidden fixed inset-0 z-50 flex items-center justify-center p-6 bg-slate-950/95">
    <div class="hud-glass max-w-md w-full rounded-2xl p-6 text-center space-y-3">
      <div class="text-sky-400 font-mono text-sm uppercase tracking-widest">WebGL Unavailable</div>
      <h2 class="text-xl font-bold text-white">3D Renderer Could Not Start</h2>
      <p id="webgl-error-msg" class="text-sm text-slate-300">
        Your browser or device does not currently support WebGL hardware acceleration.
      </p>
    </div>
  </div>

  <!-- ==================== HUD OVERLAY LAYER ==================== -->
  <div class="fixed inset-0 z-20 pointer-events-none flex flex-col justify-between p-3 sm:p-5 md:p-6">

    <!-- TOP BAR: Identity & Quick Links / Telemetry -->
    <header class="flex items-start justify-between gap-3 w-full">

      <!-- Top-Left: Architect Identity Badge -->
      <div class="pointer-events-auto hud-glass rounded-2xl px-4 py-3 flex items-center gap-3.5 max-w-[72%] sm:max-w-md transition-all duration-300">
        <div id="brand-emblem" class="w-10 h-10 rounded-xl bg-gradient-to-br from-sky-400 to-blue-700 flex items-center justify-center shadow-lg shadow-sky-500/25 shrink-0 font-mono font-bold text-white text-sm tracking-tighter">
          MH
        </div>
        <div class="min-w-0">
          <div class="flex items-center gap-2 flex-wrap">
            <h1 class="text-sm sm:text-base font-bold tracking-tight text-white truncate">
              Mohammad Huzaifa
            </h1>
            <span class="inline-flex items-center gap-1.5 px-2 py-0.5 rounded-full text-[10px] font-mono font-semibold bg-sky-500/15 text-sky-300 border border-sky-400/30">
              <span class="w-1.5 h-1.5 rounded-full bg-emerald-400 pulse-dot"></span>
              ZAFORGE ONLINE
            </span>
          </div>
          <p class="text-[11px] sm:text-xs text-slate-300/90 font-mono truncate mt-0.5">
            Frontend Architect • CS Student • Aspiring SWE
          </p>
        </div>
      </div>

      <!-- Top-Right: Telemetry & Quick Action Links -->
      <div class="pointer-events-auto flex flex-col items-end gap-2">
        <div class="hud-glass rounded-2xl px-3 py-2 flex items-center gap-2">
          <!-- Sound Toggle Button -->
          <button id="btn-audio" type="button" title="Toggle Synth Sound FX"
            class="px-2.5 py-1.5 rounded-xl text-xs font-mono font-medium bg-slate-800/70 hover:bg-sky-500/20 text-slate-300 hover:text-sky-300 border border-slate-700/80 hover:border-sky-400/40 transition-all flex items-center gap-1.5">
            <span id="audio-icon">🔇</span>
            <span class="hidden sm:inline" id="audio-label">SFX Off</span>
          </button>

          <!-- Live FPS Telemetry -->
          <div class="hidden md:flex items-center gap-1.5 px-2.5 py-1.5 rounded-xl bg-slate-900/70 border border-slate-800 text-[11px] font-mono text-sky-300">
            <span class="text-slate-400">FPS</span>
            <span id="fps-counter" class="font-bold">60</span>
          </div>

          <!-- External Links -->
          <a href="https://zaforgevercelapp.vercel.app/" target="_blank" rel="noopener noreferrer"
            class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-sky-500/20 hover:bg-sky-500/35 text-sky-200 border border-sky-400/40 transition-all">
            Zaforge ↗
          </a>
          <a href="https://github.com/mohammad43268" target="_blank" rel="noopener noreferrer"
            class="hidden sm:inline-flex px-3 py-1.5 rounded-xl text-xs font-semibold bg-slate-800/80 hover:bg-slate-700/80 text-slate-200 border border-slate-700 transition-all">
            GitHub
          </a>
        </div>

        <!-- Subtle interaction hint -->
        <div class="hidden sm:block text-[11px] font-mono text-slate-400/80 px-2">
          Drag to orbit • Scroll to zoom • Click glowing nodes
        </div>
      </div>
    </header>

    <!-- FLOATING 3D NODE TOOLTIP (Positioned dynamically via 3D -> 2D projection) -->
    <div id="node-tooltip"
      class="hidden fixed z-30 pointer-events-none px-3 py-1.5 rounded-xl bg-slate-950/90 border border-sky-400/40 shadow-xl backdrop-blur-md text-xs font-mono text-sky-200 -translate-x-1/2 -translate-y-full transition-opacity duration-150">
    </div>

    <!-- BOTTOM AREA: Inspector Card + Control Dock -->
    <footer class="flex flex-col lg:flex-row items-center lg:items-end justify-between gap-3 w-full">

      <!-- Bottom-Left: Active Pillar Inspector Card -->
      <aside id="inspector-card" class="pointer-events-auto hud-glass rounded-2xl p-3.5 sm:p-4 w-full max-w-md lg:max-w-sm transition-all duration-300">
        <div class="flex items-center justify-between gap-2 mb-1.5">
          <div class="flex items-center gap-2">
            <span id="inspector-dot" class="w-2.5 h-2.5 rounded-full bg-sky-400 shadow-sm shadow-sky-400"></span>
            <span id="inspector-tag" class="text-[10px] font-mono uppercase tracking-widest text-sky-300">
              ARCHITECTURAL CORE
            </span>
          </div>
          <span id="inspector-index" class="text-[10px] font-mono text-slate-400">00 / 06</span>
        </div>

        <h2 id="inspector-title" class="text-sm sm:text-base font-bold text-white">
          Zaforge Singularity Engine
        </h2>
        <p id="inspector-desc" class="text-xs text-slate-300 leading-relaxed mt-1">
          Interactive 3D representation of scalable frontend architecture, C++ systems mastery, and a live procedural 3D contribution skyline underneath.
        </p>

        <!-- Quick Pillar Selector Pills -->
        <div id="pillar-pills" class="flex flex-wrap gap-1.5 mt-3">
          <!-- Populated dynamically by JavaScript -->
        </div>
      </aside>

      <!-- Bottom-Center / Right: Interactive 3D Control Dock -->
      <div class="pointer-events-auto hud-glass rounded-2xl p-2 sm:p-2.5 flex flex-wrap items-center justify-center gap-1.5 sm:gap-2">

        <!-- Theme Color Swatches -->
        <div class="flex items-center gap-1.5 px-2 py-1 rounded-xl bg-slate-900/70 border border-slate-800/90" aria-label="Color Themes">
          <button data-theme="cyan" title="Midnight Cyan" class="theme-btn w-6 h-6 rounded-full bg-gradient-to-tr from-blue-600 to-cyan-300 ring-2 ring-white/90 transition-transform hover:scale-110"></button>
          <button data-theme="solar" title="Zaforge Solar" class="theme-btn w-6 h-6 rounded-full bg-gradient-to-tr from-red-600 to-amber-300 ring-1 ring-white/25 transition-transform hover:scale-110"></button>
          <button data-theme="violet" title="Quantum Violet" class="theme-btn w-6 h-6 rounded-full bg-gradient-to-tr from-purple-600 to-pink-400 ring-1 ring-white/25 transition-transform hover:scale-110"></button>
          <button data-theme="emerald" title="Matrix Emerald" class="theme-btn w-6 h-6 rounded-full bg-gradient-to-tr from-emerald-600 to-teal-300 ring-1 ring-white/25 transition-transform hover:scale-110"></button>
        </div>

        <!-- Exploded Architectural CAD View Toggle -->
        <button id="btn-explode" type="button"
          class="px-3 py-2 rounded-xl text-xs font-mono font-semibold bg-slate-800/80 hover:bg-sky-500/25 text-slate-200 border border-slate-700 hover:border-sky-400/50 transition-all flex items-center gap-1.5">
          <span>💠</span>
          <span>Explode CAD</span>
        </button>

        <!-- Warp Overdrive Mode Toggle -->
        <button id="btn-warp" type="button"
          class="px-3 py-2 rounded-xl text-xs font-mono font-semibold bg-slate-800/80 hover:bg-sky-500/25 text-slate-200 border border-slate-700 hover:border-sky-400/50 transition-all flex items-center gap-1.5">
          <span>⚡</span>
          <span>Warp Drive</span>
        </button>

        <!-- Auto-Orbit Toggle -->
        <button id="btn-orbit" type="button"
          class="px-3 py-2 rounded-xl text-xs font-mono font-semibold bg-sky-500/20 text-sky-200 border border-sky-400/50 transition-all flex items-center gap-1.5">
          <span>🔄</span>
          <span class="hidden sm:inline">Orbit</span>
        </button>

        <!-- Reset Camera View -->
        <button id="btn-reset" type="button" title="Reset Camera"
          class="px-3 py-2 rounded-xl text-xs font-mono font-semibold bg-slate-800/80 hover:bg-slate-700 text-slate-300 border border-slate-700 transition-all">
          ↺
        </button>
      </div>
    </footer>
  </div>

  <!-- ==================== THREE.JS & INTERACTION LOGIC ==================== -->
  <script>
    (function () {
      'use strict';

      // =========================================================================
      // 1. CONFIGURATION DATA: Themes & Orbiting Skill Constellation Nodes
      // =========================================================================
      const THEMES = {
        cyan: {
          name: 'Midnight Cyan',
          bg: 0x050811,
          fog: 0x050811,
          primary: 0x38bdf8,
          secondary: 0x0e75b6,
          accent: 0x00f0ff,
          emissive: 0x074b7a,
          gridMain: 0x1e3a5f,
          gridSub: 0x0c192c,
          cssHex: '#38bdf8',
        },
        solar: {
          name: 'Zaforge Solar',
          bg: 0x0e0705,
          fog: 0x0e0705,
          primary: 0xf59e0b,
          secondary: 0xef4444,
          accent: 0xfde047,
          emissive: 0x7c2d12,
          gridMain: 0x5c2415,
          gridSub: 0x24100b,
          cssHex: '#f59e0b',
        },
        violet: {
          name: 'Quantum Violet',
          bg: 0x090512,
          fog: 0x090512,
          primary: 0xa855f7,
          secondary: 0xec4899,
          accent: 0xe879f9,
          emissive: 0x4c1d95,
          gridMain: 0x3b1b5e,
          gridSub: 0x190b29,
          cssHex: '#a855f7',
        },
        emerald: {
          name: 'Matrix Emerald',
          bg: 0x040d0a,
          fog: 0x040d0a,
          primary: 0x10b981,
          secondary: 0x14b8a6,
          accent: 0x6ee7b7,
          emissive: 0x064e3b,
          gridMain: 0x114536,
          gridSub: 0x081f18,
          cssHex: '#10b981',
        },
      };

      // Orbiting 3D Nodes representing Mohammad Huzaifa's core engineering pillars
      const PILLARS = [
        {
          id: 'core',
          short: 'Core',
          tag: 'ARCHITECTURAL CORE',
          title: 'Zaforge Singularity Engine',
          desc: 'Interactive 3D showcase of scalable frontend architecture, C++ systems engineering, and a live procedural 3D contribution skyline.',
          radius: 0,
          speed: 0,
          angle: 0,
          yOffset: 0,
        },
        {
          id: 'zaforge',
          short: 'Zaforge',
          tag: 'FLAGSHIP SYSTEM',
          title: 'Zaforge — Frontend Architecture',
          desc: 'Primary engineering project applying modular design systems, high-FPS rendering pipelines, and TypeScript-first architecture.',
          radius: 4.9,
          speed: 0.34,
          angle: 0.2,
          yOffset: 0.8,
        },
        {
          id: 'frontend',
          short: 'React/TS',
          tag: 'FRONTEND ECOSYSTEM',
          title: 'TypeScript • React • Next.js',
          desc: 'Crafting responsive, accessible, production-grade web applications with Tailwind CSS, Figma precision, and state optimization.',
          radius: 5.5,
          speed: 0.27,
          angle: 1.4,
          yOffset: -0.6,
        },
        {
          id: 'cpp',
          short: 'C++ & DSA',
          tag: 'ALGORITHMS & SYSTEMS',
          title: 'C++ • STL • Problem Solving',
          desc: 'Building strong computer science fundamentals in Data Structures, Algorithms, memory efficiency, and competitive programming.',
          radius: 6.1,
          speed: 0.22,
          angle: 2.6,
          yOffset: 1.1,
        },
        {
          id: 'threejs',
          short: '3D / WebGL',
          tag: 'SPATIAL & DESKTOP',
          title: 'Three.js • Electron • Blender',
          desc: 'Exploring real-time 3D graphics on the web, Unreal/Blender pipelines, and cross-platform desktop engineering with Electron.js.',
          radius: 5.2,
          speed: 0.31,
          angle: 3.9,
          yOffset: -0.9,
        },
        {
          id: 'backend',
          short: 'Backend',
          tag: 'FULL-STACK & DEVOPS',
          title: 'Node.js • Docker • Kubernetes',
          desc: 'Connecting resilient Express/Python APIs, MongoDB & MySQL databases, and containerized deployments for end-to-end systems.',
          radius: 5.8,
          speed: 0.25,
          angle: 5.1,
          yOffset: 0.4,
        },
        {
          id: 'gsoc',
          short: 'GSoC / OSS',
          tag: 'GLOBAL MISSION',
          title: 'Open Source & International SWE',
          desc: 'Actively preparing for Google Summer of Code (GSoC), open-source engineering collaborations, and global Software Engineering roles.',
          radius: 6.5,
          speed: 0.19,
          angle: 0.9,
          yOffset: -1.2,
        },
      ];

      // =========================================================================
      // 2. APPLICATION STATE
      // =========================================================================
      const state = {
        currentThemeKey: 'cyan',
        isExploded: false,
        explodeProgress: 0,     // Smoothly lerps between 0 (assembled) and 1 (exploded)
        isWarp: false,
        warpProgress: 0,        // Smoothly lerps between 0 and 1
        autoOrbit: true,
        audioEnabled: false,
        activePillarIndex: 0,
        hoveredNode: null,

        // Spherical Camera Coordinates for smooth mouse/touch orbiting
        cam: {
          theta: 0.45,
          phi: 1.18,
          radius: 13.5,
          targetTheta: 0.45,
          targetPhi: 1.18,
          targetRadius: 13.5,
          lookAt: new THREE.Vector3(0, -0.3, 0),
          targetLookAt: new THREE.Vector3(0, -0.3, 0),
        },

        // Pointer drag state
        pointer: {
          isDown: false,
          lastX: 0,
          lastY: 0,
          dragDistance: 0,
          mouseNdc: new THREE.Vector2(-99, -99),
          screenX: 0,
          screenY: 0,
          pinchDist: 0,
        },
      };

      // Three.js object references
      let scene, camera, renderer, clock;
      let coreGroup, innerCore, outerCage, shieldRing1, shieldRing2, shieldRing3;
      let shardsGroup;
      let constellationGroup, nodeMeshes = [], beamGeometry, beamLines;
      let skylineMesh, skylineGrid;
      let skylineData = [];
      let starParticles, starGeo;
      let lightPrimary, lightSecondary, lightAccent, ambientLight;
      let raycaster;

      // Tone.js procedural synth references
      let uiSynth = null;
      let padSynth = null;

      // FPS tracker
      let frameCount = 0;
      let lastFpsTime = performance.now();

      // =========================================================================
      // 3. PROCEDURAL AUDIO HELPERS (Tone.js — zero external sound URLs)
      // =========================================================================
      function initAudio() {
        try {
          if (typeof Tone === 'undefined') return;
          if (!uiSynth) {
            uiSynth = new Tone.PolySynth(Tone.Synth, {
              oscillator: { type: 'triangle' },
              envelope: { attack: 0.01, decay: 0.14, sustain: 0.05, release: 0.35 },
              volume: -14,
            }).toDestination();
          }
          if (!padSynth) {
            padSynth = new Tone.FMSynth({
              harmonicity: 2,
              modulationIndex: 3.5,
              envelope: { attack: 0.05, decay: 0.4, sustain: 0.1, release: 0.6 },
              volume: -18,
            }).toDestination();
          }
        } catch (err) {
          console.warn('Audio init skipped:', err);
        }
      }

      function playTone(notes, duration = '16n', useFM = false) {
        if (!state.audioEnabled) return;
        try {
          initAudio();
          if (useFM && padSynth) {
            padSynth.triggerAttackRelease(Array.isArray(notes) ? notes[0] : notes, duration);
          } else if (uiSynth) {
            uiSynth.triggerAttackRelease(notes, duration);
          }
        } catch (err) {
          // Safely ignore audio unlock issues
        }
      }

      // =========================================================================
      // 4. PROCEDURAL GLOW TEXTURE GENERATOR (Canvas 2D -> THREE.CanvasTexture)
      //    Avoids any external image URLs while giving crisp glowing particles
      // =========================================================================
      function createGlowSpriteTexture() {
        const size = 64;
        const canvas = document.createElement('canvas');
        canvas.width = size;
        canvas.height = size;
        const ctx = canvas.getContext('2d');

        const grad = ctx.createRadialGradient(size / 2, size / 2, 0, size / 2, size / 2, size / 2);
        grad.addColorStop(0, 'rgba(255, 255, 255, 1)');
        grad.addColorStop(0.25, 'rgba(180, 235, 255, 0.85)');
        grad.addColorStop(0.55, 'rgba(56, 189, 248, 0.25)');
        grad.addColorStop(1, 'rgba(0, 0, 0, 0)');

        ctx.fillStyle = grad;
        ctx.fillRect(0, 0, size, size);

        const tex = new THREE.CanvasTexture(canvas);
        tex.needsUpdate = true;
        return tex;
      }

      // =========================================================================
      // 5. THREE.JS SCENE CONSTRUCTION
      // =========================================================================
      function initThreeScene() {
        const canvas = document.getElementById('scene-canvas');
        const theme = THEMES[state.currentThemeKey];

        // Scene & Depth Fog
        scene = new THREE.Scene();
        scene.background = new THREE.Color(theme.bg);
        scene.fog = new THREE.FogExp2(theme.fog, 0.028);

        // Camera
        const width = window.innerWidth;
        const height = window.innerHeight;
        camera = new THREE.PerspectiveCamera(48, width / height, 0.1, 160);

        // Renderer
        renderer = new THREE.WebGLRenderer({
          canvas: canvas,
          antialias: true,
          powerPreference: 'high-performance',
        });
        renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
        renderer.setSize(width, height, false);
        renderer.toneMapping = THREE.ACESFilmicToneMapping;
        renderer.toneMappingExposure = 1.15;

        clock = new THREE.Clock();
        raycaster = new THREE.Raycaster();

        // Build all 3D Subsystems
        setupLighting(theme);
        buildArchitecturalCore(theme);
        buildSkillConstellation(theme);
        buildContributionSkyline(theme);
        buildStarfield(theme);
      }

      /**
       * Dynamic 3-Point Orbital Lighting System
       */
      function setupLighting(theme) {
        ambientLight = new THREE.AmbientLight(0x8bb8e8, 0.45);
        scene.add(ambientLight);

        const dirLight = new THREE.DirectionalLight(0xffffff, 0.8);
        dirLight.position.set(10, 18, 12);
        scene.add(dirLight);

        lightPrimary = new THREE.PointLight(theme.primary, 3.2, 30);
        lightPrimary.position.set(6, 5, 6);
        scene.add(lightPrimary);

        lightSecondary = new THREE.PointLight(theme.secondary, 2.8, 30);
        lightSecondary.position.set(-7, -3, -5);
        scene.add(lightSecondary);

        lightAccent = new THREE.PointLight(theme.accent, 2.2, 22);
        lightAccent.position.set(0, 3, -6);
        scene.add(lightAccent);
      }

      /**
       * Central 3D Focal Point: "The Zaforge Singularity"
       * Combines faceted metallic crystal, glowing wireframe lattice,
       * triple gyroscopic orbital rings, and floating architectural shards.
       */
      function buildArchitecturalCore(theme) {
        coreGroup = new THREE.Group();
        coreGroup.position.set(0, 0.7, 0);
        scene.add(coreGroup);

        // 1. Inner Faceted Obsidian-Metal Crystal Core
        const innerGeo = new THREE.IcosahedronGeometry(1.42, 1);
        const innerMat = new THREE.MeshStandardMaterial({
          color: 0x0f172a,
          emissive: theme.emissive,
          emissiveIntensity: 0.85,
          metalness: 0.88,
          roughness: 0.18,
          flatShading: true,
        });
        innerCore = new THREE.Mesh(innerGeo, innerMat);
        coreGroup.add(innerCore);

        // 2. Outer Geodesic Wireframe Cage
        const cageGeo = new THREE.IcosahedronGeometry(1.92, 1);
        const cageMat = new THREE.MeshBasicMaterial({
          color: theme.primary,
          wireframe: true,
          transparent: true,
          opacity: 0.48,
        });
        outerCage = new THREE.Mesh(cageGeo, cageMat);
        coreGroup.add(outerCage);

        // 3. Triple Gyroscopic Rings with Precision Architectural Studs
        const createGyroRing = (radius, tube, colorHex, tiltX, tiltY) => {
          const ringGroup = new THREE.Group();
          const torusGeo = new THREE.TorusGeometry(radius, tube, 16, 96);
          const torusMat = new THREE.MeshStandardMaterial({
            color: colorHex,
            emissive: colorHex,
            emissiveIntensity: 0.4,
            metalness: 0.85,
            roughness: 0.22,
          });
          const torusMesh = new THREE.Mesh(torusGeo, torusMat);
          ringGroup.add(torusMesh);

          // Add 8 small geometric tick markers around each ring
          const tickGeo = new THREE.BoxGeometry(0.11, 0.11, 0.24);
          const tickMat = new THREE.MeshBasicMaterial({ color: 0xffffff });
          for (let i = 0; i < 8; i++) {
            const angle = (i / 8) * Math.PI * 2;
            const tick = new THREE.Mesh(tickGeo, tickMat);
            tick.position.set(Math.cos(angle) * radius, Math.sin(angle) * radius, 0);
            tick.rotation.z = angle;
            ringGroup.add(tick);
          }

          ringGroup.rotation.set(tiltX, tiltY, 0);
          return ringGroup;
        };

        shieldRing1 = createGyroRing(2.55, 0.032, theme.primary, Math.PI * 0.35, 0.2);
        shieldRing2 = createGyroRing(3.05, 0.024, theme.secondary, -Math.PI * 0.28, 0.7);
        shieldRing3 = createGyroRing(3.55, 0.018, theme.accent, Math.PI * 0.5, -0.4);

        coreGroup.add(shieldRing1, shieldRing2, shieldRing3);

        // 4. Floating Geometric Shards (Expand dramatically in "Explode CAD" mode)
        shardsGroup = new THREE.Group();
        coreGroup.add(shardsGroup);

        const shardGeo = new THREE.OctahedronGeometry(0.18, 0);
        for (let i = 0; i < 24; i++) {
          const shardMat = new THREE.MeshStandardMaterial({
            color: i % 2 === 0 ? theme.primary : theme.accent,
            emissive: theme.emissive,
            emissiveIntensity: 0.6,
            metalness: 0.9,
            roughness: 0.15,
          });
          const shard = new THREE.Mesh(shardGeo, shardMat);

          // Distribute evenly around a Fibonacci sphere
          const phi = Math.acos(1 - (2 * (i + 0.5)) / 24);
          const theta = Math.PI * (1 + Math.sqrt(5)) * i;
          const baseRadius = 2.25 + (i % 3) * 0.28;

          const dir = new THREE.Vector3(
            Math.sin(phi) * Math.cos(theta),
            Math.cos(phi),
            Math.sin(phi) * Math.sin(theta)
          );

          shard.userData = {
            dir: dir,
            baseRadius: baseRadius,
            phase: i * 0.65,
          };
          shard.position.copy(dir).multiplyScalar(baseRadius);
          shardsGroup.add(shard);
        }
      }

      /**
       * Orbiting Interactive 3D Skill Nodes + Dynamic Energy Tether Beams
       */
      function buildSkillConstellation(theme) {
        constellationGroup = new THREE.Group();
        constellationGroup.position.set(0, 0.7, 0);
        scene.add(constellationGroup);

        const nodeGeo = new THREE.OctahedronGeometry(0.34, 0);
        const haloGeo = new THREE.TorusGeometry(0.52, 0.018, 8, 32);

        // Skip index 0 because index 0 is the central core itself
        for (let i = 1; i < PILLARS.length; i++) {
          const pillar = PILLARS[i];

          const nodeMat = new THREE.MeshStandardMaterial({
            color: theme.accent,
            emissive: theme.primary,
            emissiveIntensity: 0.75,
            metalness: 0.7,
            roughness: 0.2,
          });
          const node = new THREE.Mesh(nodeGeo, nodeMat);

          // Add small orbital halo ring around each clickable node
          const haloMat = new THREE.MeshBasicMaterial({
            color: theme.primary,
            transparent: true,
            opacity: 0.65,
          });
          const halo = new THREE.Mesh(haloGeo, haloMat);
          node.add(halo);

          node.userData = {
            pillarIndex: i,
            pillar: pillar,
            halo: halo,
          };

          constellationGroup.add(node);
          nodeMeshes.push(node);
        }

        // Dynamic line segments connecting the center core to each orbiting node
        const beamPositions = new Float32Array(nodeMeshes.length * 2 * 3);
        beamGeometry = new THREE.BufferGeometry();
        beamGeometry.setAttribute('position', new THREE.BufferAttribute(beamPositions, 3));

        const beamMaterial = new THREE.LineBasicMaterial({
          color: theme.primary,
          transparent: true,
          opacity: 0.35,
        });

        beamLines = new THREE.LineSegments(beamGeometry, beamMaterial);
        constellationGroup.add(beamLines);
      }

      /**
       * 3D Procedural GitHub Contribution Skyline Floor (InstancedMesh for 60 FPS)
       * Renders a 14 x 14 matrix of glowing 3D towers pulsing beneath the core.
       */
      function buildContributionSkyline(theme) {
        const gridSize = 14;
        const count = gridSize * gridSize;
        const spacing = 1.05;
        const offset = ((gridSize - 1) * spacing) / 2;

        const towerGeo = new THREE.BoxGeometry(0.56, 1, 0.56);
        // Shift pivot to the bottom of the box so scaling Y grows cleanly upward
        towerGeo.translate(0, 0.5, 0);

        const towerMat = new THREE.MeshStandardMaterial({
          color: 0xffffff,
          emissive: theme.emissive,
          emissiveIntensity: 0.42,
          metalness: 0.78,
          roughness: 0.28,
        });

        skylineMesh = new THREE.InstancedMesh(towerGeo, towerMat, count);
        skylineMesh.position.set(0, -4.35, 0);

        const dummy = new THREE.Object3D();
        const color = new THREE.Color();
        const cPrimary = new THREE.Color(theme.primary);
        const cSecondary = new THREE.Color(theme.secondary);
        const cDark = new THREE.Color(0x0f172a);

        let idx = 0;
        for (let x = 0; x < gridSize; x++) {
          for (let z = 0; z < gridSize; z++) {
            const px = x * spacing - offset;
            const pz = z * spacing - offset;
            const distFromCenter = Math.hypot(px, pz);

            // Deterministic artistic height pattern resembling active commit clusters
            const wave =
              Math.sin(x * 0.65) * Math.cos(z * 0.65) * 0.6 +
              Math.sin((x + z) * 0.45) * 0.45;
            const baseHeight = Math.max(0.18, (1.45 - distFromCenter * 0.11) + wave * 0.75);

            skylineData.push({
              x: px,
              z: pz,
              dist: distFromCenter,
              baseHeight: baseHeight,
              phase: x * 0.4 + z * 0.55,
            });

            dummy.position.set(px, 0, pz);
            dummy.scale.set(1, baseHeight, 1);
            dummy.updateMatrix();
            skylineMesh.setMatrixAt(idx, dummy.matrix);

            // Color gradient based on tower height
            const norm = Math.min(1, baseHeight / 2.2);
            color.copy(cDark).lerp(cSecondary, norm * 0.75).lerp(cPrimary, Math.max(0, norm - 0.35));
            skylineMesh.setColorAt(idx, color);

            idx++;
          }
        }

        skylineMesh.instanceMatrix.needsUpdate = true;
        if (skylineMesh.instanceColor) skylineMesh.instanceColor.needsUpdate = true;
        scene.add(skylineMesh);

        // Sleek Architectural Wireframe Grid underneath the contribution towers
        skylineGrid = new THREE.GridHelper(32, 32, theme.gridMain, theme.gridSub);
        skylineGrid.position.set(0, -4.38, 0);
        scene.add(skylineGrid);
      }

      /**
       * Deep 3D Starfield & Nebula Dust (1,800 particles)
       */
      function buildStarfield(theme) {
        const starCount = 1800;
        const positions = new Float32Array(starCount * 3);
        const velocities = new Float32Array(starCount);

        for (let i = 0; i < starCount; i++) {
          const r = 14 + Math.random() * 48;
          const theta = Math.random() * Math.PI * 2;
          const phi = Math.acos(2 * Math.random() - 1);

          positions[i * 3] = r * Math.sin(phi) * Math.cos(theta);
          positions[i * 3 + 1] = r * Math.cos(phi);
          positions[i * 3 + 2] = r * Math.sin(phi) * Math.sin(theta);
          velocities[i] = 0.4 + Math.random() * 1.4;
        }

        starGeo = new THREE.BufferGeometry();
        starGeo.setAttribute('position', new THREE.BufferAttribute(positions, 3));
        starGeo.userData = { velocities: velocities };

        const starMat = new THREE.PointsMaterial({
          color: theme.primary,
          size: 0.24,
          map: createGlowSpriteTexture(),
          transparent: true,
          opacity: 0.85,
          depthWrite: false,
          blending: THREE.AdditiveBlending,
        });

        starParticles = new THREE.Points(starGeo, starMat);
        scene.add(starParticles);
      }

      // =========================================================================
      // 6. DYNAMIC THEME SWITCHER
      // =========================================================================
      function applyTheme(themeKey) {
        if (!THEMES[themeKey]) return;
        state.currentThemeKey = themeKey;
        const t = THEMES[themeKey];

        scene.background.setHex(t.bg);
        scene.fog.color.setHex(t.fog);

        lightPrimary.color.setHex(t.primary);
        lightSecondary.color.setHex(t.secondary);
        lightAccent.color.setHex(t.accent);

        innerCore.material.emissive.setHex(t.emissive);
        outerCage.material.color.setHex(t.primary);

        // Update gyro ring materials
        shieldRing1.children[0].material.color.setHex(t.primary);
        shieldRing1.children[0].material.emissive.setHex(t.primary);
        shieldRing2.children[0].material.color.setHex(t.secondary);
        shieldRing2.children[0].material.emissive.setHex(t.secondary);
        shieldRing3.children[0].material.color.setHex(t.accent);
        shieldRing3.children[0].material.emissive.setHex(t.accent);

        // Update floating shards
        shardsGroup.children.forEach((shard, i) => {
          shard.material.color.setHex(i % 2 === 0 ? t.primary : t.accent);
          shard.material.emissive.setHex(t.emissive);
        });

        // Update constellation nodes & beams
        nodeMeshes.forEach((node) => {
          node.material.color.setHex(t.accent);
          node.material.emissive.setHex(t.primary);
          node.userData.halo.material.color.setHex(t.primary);
        });
        beamLines.material.color.setHex(t.primary);

        // Update 3D contribution skyline colors
        skylineMesh.material.emissive.setHex(t.emissive);
        const color = new THREE.Color();
        const cPrimary = new THREE.Color(t.primary);
        const cSecondary = new THREE.Color(t.secondary);
        const cDark = new THREE.Color(0x0f172a);
        for (let i = 0; i < skylineData.length; i++) {
          const norm = Math.min(1, skylineData[i].baseHeight / 2.2);
          color.copy(cDark).lerp(cSecondary, norm * 0.75).lerp(cPrimary, Math.max(0, norm - 0.35));
          skylineMesh.setColorAt(i, color);
        }
        if (skylineMesh.instanceColor) skylineMesh.instanceColor.needsUpdate = true;

        // Replace grid colors cleanly
        scene.remove(skylineGrid);
        skylineGrid.geometry.dispose();
        skylineGrid = new THREE.GridHelper(32, 32, t.gridMain, t.gridSub);
        skylineGrid.position.set(0, -4.38, 0);
        scene.add(skylineGrid);

        // Update starfield tint
        starParticles.material.color.setHex(t.primary);

        // Update HUD indicator dot & active ring
        const dot = document.getElementById('inspector-dot');
        if (dot) dot.style.backgroundColor = t.cssHex;

        document.querySelectorAll('.theme-btn').forEach((btn) => {
          const active = btn.dataset.theme === themeKey;
          btn.classList.toggle('ring-2', active);
          btn.classList.toggle('ring-white/90', active);
          btn.classList.toggle('ring-1', !active);
          btn.classList.toggle('ring-white/25', !active);
        });

        playTone(['C5', 'E5', 'G5'], '16n');
      }

      // =========================================================================
      // 7. HUD INSPECTOR & PILLAR FOCUS LOGIC
      // =========================================================================
      function selectPillar(index, playSound = true) {
        const pillar = PILLARS[index];
        if (!pillar) return;
        state.activePillarIndex = index;

        document.getElementById('inspector-tag').textContent = pillar.tag;
        document.getElementById('inspector-title').textContent = pillar.title;
        document.getElementById('inspector-desc').textContent = pillar.desc;
        document.getElementById('inspector-index').textContent = `0${index} / 0${PILLARS.length - 1}`;

        // Highlight active pill
        document.querySelectorAll('.pillar-pill').forEach((el, idx) => {
          const isActive = idx === index;
          el.className = isActive
            ? 'pillar-pill px-2.5 py-1 rounded-lg text-[11px] font-mono font-semibold bg-sky-500/30 text-white border border-sky-400/70 transition-all cursor-pointer'
            : 'pillar-pill px-2.5 py-1 rounded-lg text-[11px] font-mono font-medium bg-slate-800/70 hover:bg-slate-700/80 text-slate-300 border border-slate-700/80 transition-all cursor-pointer';
        });

        // Gently adjust camera distance on focus
        if (index === 0) {
          state.cam.targetRadius = 13.5;
          state.cam.targetLookAt.set(0, -0.3, 0);
        } else {
          state.cam.targetRadius = 11.2;
        }

        if (playSound) {
          const notes = ['C4', 'D4', 'E4', 'G4', 'A4', 'B4', 'C5'];
          playTone(notes[index % notes.length], '16n');
        }
      }

      function buildPillarPills() {
        const container = document.getElementById('pillar-pills');
        container.innerHTML = '';
        PILLARS.forEach((pillar, idx) => {
          const btn = document.createElement('button');
          btn.type = 'button';
          btn.textContent = pillar.short;
          btn.addEventListener('click', () => selectPillar(idx, true));
          container.appendChild(btn);
        });
        selectPillar(0, false);
      }

      // =========================================================================
      // 8. MOUSE, TOUCH & UI EVENT LISTENERS
      // =========================================================================
      function bindEvents() {
        const canvas = document.getElementById('scene-canvas');

        // --- Mouse Orbit & Hover ---
        canvas.addEventListener('mousedown', (e) => {
          state.pointer.isDown = true;
          state.pointer.lastX = e.clientX;
          state.pointer.lastY = e.clientY;
          state.pointer.dragDistance = 0;
        });

        window.addEventListener('mousemove', (e) => {
          state.pointer.screenX = e.clientX;
          state.pointer.screenY = e.clientY;
          state.pointer.mouseNdc.x = (e.clientX / window.innerWidth) * 2 - 1;
          state.pointer.mouseNdc.y = -(e.clientY / window.innerHeight) * 2 + 1;

          if (!state.pointer.isDown) return;
          const dx = e.clientX - state.pointer.lastX;
          const dy = e.clientY - state.pointer.lastY;
          state.pointer.lastX = e.clientX;
          state.pointer.lastY = e.clientY;
          state.pointer.dragDistance += Math.hypot(dx, dy);

          state.cam.targetTheta -= dx * 0.0065;
          state.cam.targetPhi = Math.max(0.32, Math.min(Math.PI * 0.49, state.cam.targetPhi - dy * 0.0055));
        });

        window.addEventListener('mouseup', () => {
          // If it was a crisp click (not a drag), check if user clicked a 3D orbiting node
          if (state.pointer.isDown && state.pointer.dragDistance < 6) {
            checkNodeClick();
          }
          state.pointer.isDown = false;
        });

        // --- Mouse Wheel Zoom ---
        canvas.addEventListener(
          'wheel',
          (e) => {
            e.preventDefault();
            state.cam.targetRadius = Math.max(6.8, Math.min(22, state.cam.targetRadius + e.deltaY * 0.008));
          },
          { passive: false }
        );

        // --- Touch Orbit & Pinch-to-Zoom ---
        canvas.addEventListener(
          'touchstart',
          (e) => {
            if (e.touches.length === 1) {
              state.pointer.isDown = true;
              state.pointer.lastX = e.touches[0].clientX;
              state.pointer.lastY = e.touches[0].clientY;
              state.pointer.dragDistance = 0;
              state.pointer.mouseNdc.x = (e.touches[0].clientX / window.innerWidth) * 2 - 1;
              state.pointer.mouseNdc.y = -(e.touches[0].clientY / window.innerHeight) * 2 + 1;
            } else if (e.touches.length === 2) {
              state.pointer.isDown = false;
              state.pointer.pinchDist = Math.hypot(
                e.touches[0].clientX - e.touches[1].clientX,
                e.touches[0].clientY - e.touches[1].clientY
              );
            }
          },
          { passive: true }
        );

        canvas.addEventListener(
          'touchmove',
          (e) => {
            if (e.touches.length === 1 && state.pointer.isDown) {
              const dx = e.touches[0].clientX - state.pointer.lastX;
              const dy = e.touches[0].clientY - state.pointer.lastY;
              state.pointer.lastX = e.touches[0].clientX;
              state.pointer.lastY = e.touches[0].clientY;
              state.pointer.dragDistance += Math.hypot(dx, dy);

              state.cam.targetTheta -= dx * 0.008;
              state.cam.targetPhi = Math.max(0.32, Math.min(Math.PI * 0.49, state.cam.targetPhi - dy * 0.0065));
            } else if (e.touches.length === 2) {
              const dist = Math.hypot(
                e.touches[0].clientX - e.touches[1].clientX,
                e.touches[0].clientY - e.touches[1].clientY
              );
              const delta = state.pointer.pinchDist - dist;
              state.pointer.pinchDist = dist;
              state.cam.targetRadius = Math.max(6.8, Math.min(22, state.cam.targetRadius + delta * 0.035));
            }
          },
          { passive: true }
        );

        canvas.addEventListener('touchend', () => {
          if (state.pointer.isDown && state.pointer.dragDistance < 10) {
            checkNodeClick();
          }
          state.pointer.isDown = false;
        });

        // --- HUD Buttons ---
        document.querySelectorAll('.theme-btn').forEach((btn) => {
          btn.addEventListener('click', () => applyTheme(btn.dataset.theme));
        });

        const btnExplode = document.getElementById('btn-explode');
        btnExplode.addEventListener('click', () => {
          state.isExploded = !state.isExploded;
          btnExplode.classList.toggle('bg-sky-500/25', state.isExploded);
          btnExplode.classList.toggle('border-sky-400/70', state.isExploded);
          btnExplode.classList.toggle('text-white', state.isExploded);
          playTone(state.isExploded ? ['E4', 'B4', 'E5'] : ['E5', 'B4', 'E4'], '8n');
        });

        const btnWarp = document.getElementById('btn-warp');
        btnWarp.addEventListener('click', () => {
          state.isWarp = !state.isWarp;
          btnWarp.classList.toggle('bg-sky-500/25', state.isWarp);
          btnWarp.classList.toggle('border-sky-400/70', state.isWarp);
          btnWarp.classList.toggle('text-white', state.isWarp);
          playTone(state.isWarp ? 'C3' : 'G2', '4n', true);
        });

        const btnOrbit = document.getElementById('btn-orbit');
        btnOrbit.addEventListener('click', () => {
          state.autoOrbit = !state.autoOrbit;
          btnOrbit.classList.toggle('bg-sky-500/20', state.autoOrbit);
          btnOrbit.classList.toggle('border-sky-400/50', state.autoOrbit);
          btnOrbit.classList.toggle('text-sky-200', state.autoOrbit);
          btnOrbit.classList.toggle('bg-slate-800/80', !state.autoOrbit);
          btnOrbit.classList.toggle('text-slate-400', !state.autoOrbit);
          playTone('A4', '32n');
        });

        document.getElementById('btn-reset').addEventListener('click', () => {
          state.cam.targetTheta = 0.45;
          state.cam.targetPhi = 1.18;
          state.cam.targetRadius = 13.5;
          state.cam.targetLookAt.set(0, -0.3, 0);
          selectPillar(0, true);
        });

        // Audio toggle button (unlocks Web Audio API cleanly on user gesture)
        const btnAudio = document.getElementById('btn-audio');
        btnAudio.addEventListener('click', async () => {
          try {
            if (typeof Tone !== 'undefined' && Tone.context.state !== 'running') {
              await Tone.start();
            }
          } catch (err) {
            console.warn('Tone start warning:', err);
          }
          state.audioEnabled = !state.audioEnabled;
          document.getElementById('audio-icon').textContent = state.audioEnabled ? '🔊' : '🔇';
          document.getElementById('audio-label').textContent = state.audioEnabled ? 'SFX On' : 'SFX Off';
          btnAudio.classList.toggle('border-sky-400/50', state.audioEnabled);
          btnAudio.classList.toggle('text-sky-300', state.audioEnabled);
          if (state.audioEnabled) playTone(['C5', 'G5'], '16n');
        });

        // Responsive Canvas Resize
        window.addEventListener('resize', handleResize);
      }

      function handleResize() {
        if (!camera || !renderer) return;
        const w = window.innerWidth;
        const h = window.innerHeight;
        camera.aspect = w / h;
        camera.updateProjectionMatrix();
        renderer.setSize(w, h, false);
      }

      /**
       * Raycasting helper to select clicked 3D orbiting nodes
       */
      function checkNodeClick() {
        raycaster.setFromCamera(state.pointer.mouseNdc, camera);
        const hits = raycaster.intersectObjects(nodeMeshes, false);
        if (hits.length > 0) {
          const hitIndex = hits[0].object.userData.pillarIndex;
          selectPillar(hitIndex, true);
        }
      }

      // =========================================================================
      // 9. MAIN 60FPS ANIMATION LOOP
      // =========================================================================
      const tempDummy = new THREE.Object3D();
      const tempVec = new THREE.Vector3();

      function animate() {
        requestAnimationFrame(animate);

        const dt = Math.min(clock.getDelta(), 0.05);
        const elapsed = clock.getElapsedTime();

        // Smoothly interpolate Explode CAD and Warp Drive states
        state.explodeProgress += ((state.isExploded ? 1 : 0) - state.explodeProgress) * Math.min(1, dt * 5.5);
        state.warpProgress += ((state.isWarp ? 1 : 0) - state.warpProgress) * Math.min(1, dt * 4.0);

        const speedMult = 1 + state.warpProgress * 3.8;
        const exp = state.explodeProgress;

        // 1. Animate Central Architectural Core
        innerCore.rotation.y += dt * 0.45 * speedMult;
        innerCore.rotation.x += dt * 0.22 * speedMult;
        const corePulse = 1 + Math.sin(elapsed * (2.6 + state.warpProgress * 4)) * 0.045;
        innerCore.scale.setScalar(corePulse * (1 - exp * 0.14));

        outerCage.rotation.y -= dt * 0.32 * speedMult;
        outerCage.rotation.z += dt * 0.18 * speedMult;
        outerCage.scale.setScalar(1 + exp * 0.48);

        // Gyroscopic Rings expand & tilt smoothly
        shieldRing1.rotation.z += dt * 0.55 * speedMult;
        shieldRing1.rotation.x = Math.PI * 0.35 + Math.sin(elapsed * 0.6) * 0.15;
        shieldRing1.scale.setScalar(1 + exp * 0.32);

        shieldRing2.rotation.z -= dt * 0.42 * speedMult;
        shieldRing2.rotation.y = 0.7 + Math.cos(elapsed * 0.5) * 0.2;
        shieldRing2.scale.setScalar(1 + exp * 0.52);

        shieldRing3.rotation.z += dt * 0.3 * speedMult;
        shieldRing3.scale.setScalar(1 + exp * 0.72);

        // Animate Floating Architectural Shards
        shardsGroup.rotation.y += dt * 0.2 * speedMult;
        shardsGroup.children.forEach((shard) => {
          const { dir, baseRadius, phase } = shard.userData;
          const hoverBob = Math.sin(elapsed * 2.2 + phase) * 0.14;
          const targetR = baseRadius + exp * 2.35 + hoverBob;
          shard.position.copy(dir).multiplyScalar(targetR);
          shard.rotation.x += dt * 1.1 * speedMult;
          shard.rotation.y += dt * 0.9 * speedMult;
        });

        // 2. Animate Orbiting Skill Constellation & Live Energy Beams
        const beamAttr = beamGeometry.attributes.position;
        nodeMeshes.forEach((node, idx) => {
          const p = node.userData.pillar;
          const angle = p.angle + elapsed * p.speed * (1 + state.warpProgress * 1.4);
          const orbitR = p.radius + exp * 1.75;

          const nx = Math.cos(angle) * orbitR;
          const nz = Math.sin(angle) * orbitR;
          const ny = p.yOffset + Math.sin(elapsed * 1.4 + idx) * 0.35;

          node.position.set(nx, ny, nz);
          node.rotation.y += dt * 1.2;
          node.rotation.x += dt * 0.7;
          node.userData.halo.rotation.x = elapsed * 1.5 + idx;
          node.userData.halo.rotation.y = elapsed * 0.9;

          // Emphasize currently focused pillar node
          const isSelected = state.activePillarIndex === node.userData.pillarIndex;
          const isHovered = state.hoveredNode === node;
          const targetScale = isSelected ? 1.42 : isHovered ? 1.25 : 1.0;
          node.scale.lerp(tempVec.set(targetScale, targetScale, targetScale), Math.min(1, dt * 8));

          // Update tether beam from center (0,0,0) to node position
          beamAttr.setXYZ(idx * 2, 0, 0, 0);
          beamAttr.setXYZ(idx * 2 + 1, nx, ny, nz);
        });
        beamAttr.needsUpdate = true;

        // 3. Animate 3D Contribution Skyline Towers (rippling energy wave)
        for (let i = 0; i < skylineData.length; i++) {
          const d = skylineData[i];
          const ripple = Math.sin(elapsed * (2.0 + state.warpProgress * 4.5) - d.dist * 0.65 + d.phase * 0.25);
          const h = Math.max(0.12, d.baseHeight + ripple * (0.28 + state.warpProgress * 0.45));
          tempDummy.position.set(d.x, 0, d.z);
          tempDummy.scale.set(1, h, 1);
          tempDummy.updateMatrix();
          skylineMesh.setMatrixAt(i, tempDummy.matrix);
        }
        skylineMesh.instanceMatrix.needsUpdate = true;

        // 4. Animate Starfield Particles (Gentle drift or Hyperspace Warp!)
        const posAttr = starGeo.attributes.position;
        const vels = starGeo.userData.velocities;
        if (state.warpProgress > 0.02) {
          for (let i = 0; i < vels.length; i++) {
            let z = posAttr.getZ(i) + vels[i] * state.warpProgress * dt * 42;
            if (z > 30) z = -45;
            posAttr.setZ(i, z);
          }
          posAttr.needsUpdate = true;
        }
        starParticles.rotation.y += dt * 0.028 * speedMult;

        // 5. Orbit Dynamic Accent Lights
        lightPrimary.position.x = Math.cos(elapsed * 0.5) * 8;
        lightPrimary.position.z = Math.sin(elapsed * 0.5) * 8;
        lightSecondary.position.x = Math.cos(elapsed * 0.4 + Math.PI) * 8;
        lightSecondary.position.z = Math.sin(elapsed * 0.4 + Math.PI) * 8;

        // 6. Smooth Camera Damping & Auto-Orbit
        if (state.autoOrbit && !state.pointer.isDown) {
          state.cam.targetTheta += dt * (0.14 + state.warpProgress * 0.25);
        }

        // If user selected a specific orbiting node, softly bias camera lookAt toward it
        if (state.activePillarIndex > 0) {
          const targetNode = nodeMeshes[state.activePillarIndex - 1];
          if (targetNode) {
            state.cam.targetLookAt.set(
              targetNode.position.x * 0.35,
              targetNode.position.y * 0.35 + 0.4,
              targetNode.position.z * 0.35
            );
          }
        } else {
          state.cam.targetLookAt.set(0, -0.3, 0);
        }

        const lerpAmt = Math.min(1, dt * 6.0);
        state.cam.theta += (state.cam.targetTheta - state.cam.theta) * lerpAmt;
        state.cam.phi += (state.cam.targetPhi - state.cam.phi) * lerpAmt;
        state.cam.radius += (state.cam.targetRadius - state.cam.radius) * lerpAmt;
        state.cam.lookAt.lerp(state.cam.targetLookAt, lerpAmt);

        camera.position.set(
          state.cam.lookAt.x + state.cam.radius * Math.sin(state.cam.phi) * Math.sin(state.cam.theta),
          state.cam.lookAt.y + state.cam.radius * Math.cos(state.cam.phi),
          state.cam.lookAt.z + state.cam.radius * Math.sin(state.cam.phi) * Math.cos(state.cam.theta)
        );
        camera.lookAt(state.cam.lookAt);

        // 7. Hover Detection for Orbiting Skill Nodes (Desktop)
        updateHoverTooltip();

        // 8. Render Scene
        renderer.render(scene, camera);

        // 9. Update Live FPS Counter every 500ms
        frameCount++;
        const now = performance.now();
        if (now - lastFpsTime >= 500) {
          const fps = Math.round((frameCount * 1000) / (now - lastFpsTime));
          const fpsEl = document.getElementById('fps-counter');
          if (fpsEl) fpsEl.textContent = String(fps);
          frameCount = 0;
          lastFpsTime = now;
        }
      }

      /**
       * Projects hovered 3D node position to show a floating glass tooltip
       */
      function updateHoverTooltip() {
        const tooltip = document.getElementById('node-tooltip');
        if (state.pointer.isDown) {
          tooltip.classList.add('hidden');
          state.hoveredNode = null;
          return;
        }

        raycaster.setFromCamera(state.pointer.mouseNdc, camera);
        const hits = raycaster.intersectObjects(nodeMeshes, false);

        if (hits.length > 0) {
          const hitObj = hits[0].object;
          state.hoveredNode = hitObj;
          document.getElementById('scene-canvas').style.cursor = 'pointer';

          tooltip.textContent = `${hitObj.userData.pillar.short} — Click to Inspect`;
          tooltip.style.left = `${state.pointer.screenX}px`;
          tooltip.style.top = `${state.pointer.screenY - 14}px`;
          tooltip.classList.remove('hidden');
        } else {
          state.hoveredNode = null;
          document.getElementById('scene-canvas').style.cursor = state.pointer.isDown ? 'grabbing' : 'grab';
          tooltip.classList.add('hidden');
        }
      }

      // =========================================================================
      // 10. BOOTSTRAP ON WINDOW LOAD (with graceful WebGL error boundary)
      // =========================================================================
      window.onload = function () {
        try {
          if (typeof THREE === 'undefined') {
            throw new Error('Three.js library failed to load.');
          }
          initThreeScene();
          buildPillarPills();
          bindEvents();
          animate();
        } catch (err) {
          console.error('3D Initialization Error:', err);
          const errBox = document.getElementById('webgl-error');
          const errMsg = document.getElementById('webgl-error-msg');
          if (errMsg) errMsg.textContent = err.message || 'Unable to initialize WebGL context.';
          if (errBox) errBox.classList.remove('hidden');
        }
      };
    })();
  </script>
</body>
</html>
