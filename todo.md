# AI Cartoon Video Generator - To-Do List

This document consolidates all features, design principles, and technical requirements from the PRD, Design Document, and Tech Stack into actionable tasks.

## Phase 1: Project Setup & Foundation (MVP)
- [ ] Initialize React.js project using Vite (with TypeScript).
- [ ] Set up Tailwind CSS and `shadcn/ui` for component styling.
- [ ] Configure `Framer Motion` for UI animations.
- [ ] Set up global state management using `Zustand`.
- [ ] Implement routing using `React Router` (Dashboard, Editor, Video Library).
- [ ] Establish base UI layout (Sidebar, Main Workspace) consistent with design.
- [ ] Define global design tokens (Dark mode background: `#0F172A`, Primary: `#4A90E2`, Emotion accents: Green/Blue/Red).

## Phase 2: Core UI Components Implementation
- [ ] **Home / Dashboard Page:**
  - [ ] Create Header (Logo, User Profile, Fake Logout).
  - [ ] Add Quick Actions ("Create New Video", "My Videos").
  - [ ] Build Saved Videos Grid (Card layout with hover animations).
- [ ] **Editor Page (Main Workspace - Crucial):**
  - [ ] Build Top Input Panel (Unlimited Textarea, Language selector, Emotion preview badge, Generate button).
  - [ ] Build Center Preview Area (Canvas/Video container with glassmorphism + dynamic colors).
  - [ ] Build Bottom Timeline / Scenes Area (Horizontal scroll, Scene cards with emotion & text previews).
- [ ] **Video Library Page:**
  - [ ] Render grid of video thumbnails with Play, Download, and Delete options.
- [ ] **Character Panel (Sidebar):**
  - [ ] Add Avatar selection and expression presets UI.

## Phase 3: Core AI & Processing Logic (Frontend-only)
- [ ] **Text & Story Processing:**
  - [ ] Implement Text Splitter (divide input text into discrete sentences/scenes).
- [ ] **Emotion Detection Engine:**
  - [ ] Implement logic to parse text and map it to basic emotions (Happy, Sad, Angry, Neutral).
- [ ] **Text-to-Speech (TTS):**
  - [ ] Integrate Web Speech API (`SpeechSynthesis`) for voice narration.
  - [ ] Set up multi-language support (English, Hindi, Telugu, Tamil, etc.).
  - [ ] Dynamically modulate voice settings (pitch/speed) based on detected scene emotion.

## Phase 4: Animation & Rendering Engine
- [ ] **Cartoon Character Engine (Canvas API):**
  - [ ] Render base character properties (Face + Body) on HTML5 Canvas.
  - [ ] Implement dynamic facial expressions (Eyes, Eyebrows, Mouth) that react to scene emotions.
  - [ ] Implement continuous basic lip-sync simulation while TTS audio is playing.
- [ ] **Scene Generator (Story Orchestration):**
  - [ ] Sync text scenes linearly → Play character animation + corresponding TTS audio per scene.
- [ ] **Text-to-Image Generation (Feature Support):**
  - [ ] Allow capturing a single frame/pose of the Canvas based on text prompt to render an "animated image".

## Phase 5: Export & Storage (MVP)
- [ ] **Video Generation & Export:**
  - [ ] Implement `MediaRecorder API` to record Canvas rendering streams at 30 FPS.
  - [ ] Manage synchronized recording of Canvas visual stream + TTS audio stream into a single blob.
  - [ ] Export generated animation as `.webm`.
  - [ ] Implement UI for Auto-download option upon video generation completion.
- [ ] **Data Persistence (Local Storage):**
  - [ ] Save generated video Blobs/ObjectURLs and project metadata to browser `LocalStorage`.
- [ ] **Authentication System:**
  - [ ] Implement simple login/logout wrapper storing session state inside `LocalStorage`.

## Phase 6: Polish, Performance & Deployment
- [ ] **UI/UX Polish:**
  - [ ] Add loading states ("Generating..." shimmer effects, typing animations).
  - [ ] Ensure Canvas rendering is optimized (minimal re-renders).
  - [ ] Create smooth CSS/Framer transitions between emotion states via Canvas mapping.
- [ ] **Deployment:**
  - [ ] Deploy the frontend MVP via Vercel for free usage constraints.

## Phase 7: Future Enhancements (Post-MVP Roadmap)
- [ ] **Backend setup:** Node.js + Express.js backend with PostgreSQL (Prisma).
- [ ] **Advanced AI:** OpenAI for better prompt/emotions, ElevenLabs for advanced TTS.
- [ ] **Cloud Infra:** AWS S3 (videos), Firebase / Supabase for true user Authentication.
- [ ] **Advanced Rendering & Processing:** Migrate to server-side `FFmpeg` processing, add genuine AI avatars (3D/Three.js or Deepfakes), background generators.
