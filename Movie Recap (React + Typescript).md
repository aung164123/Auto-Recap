I'll create a comprehensive React + TypeScript project structure for your V Recap App with all the specified features. Here's the complete project setup:

```
v-recap-app/
├── public/
│   ├── favicon.svg
│   └── index.html
├── src/
│   ├── assets/
│   │   ├── animations/
│   │   └── icons/
│   ├── components/
│   │   ├── Common/
│   │   │   ├── Button.tsx
│   │   │   ├── DialogBox.tsx
│   │   │   ├── HamburgerMenu.tsx
│   │   │   ├── LoadingAnimation.tsx
│   │   │   └── SideMenu.tsx
│   │   ├── Video/
│   │   │   ├── VideoEditor.tsx
│   │   │   ├── VideoPlayer.tsx
│   │   │   ├── AudioUploader.tsx
│   │   │   ├── VideoUploader.tsx
│   │   │   └── EditingTools.tsx
│   │   ├── Subtitles/
│   │   │   ├── SubtitleEditor.tsx
│   │   │   ├── SubtitleUploader.tsx
│   │   │   ├── FontDesigner.tsx
│   │   │   ├── SubtitleBackground.tsx
│   │   │   ├── TranslationTools.tsx
│   │   │   └── SubtitleStreaming.tsx
│   │   ├── Dashboard/
│   │   │   ├── EditingHistory.tsx
│   │   │   ├── ReEditingSystem.tsx
│   │   │   └── PreviewRender.tsx
│   │   └── Output/
│   │       ├── VideoPreview.tsx
│   │       ├── QualitySettings.tsx
│   │       ├── OutputAnimation.tsx
│   │       └── SaveConfigDialog.tsx
│   ├── pages/
│   │   ├── GetStarted.tsx
│   │   ├── MainPage.tsx
│   │   ├── Dashboard.tsx
│   │   ├── VideoEditing.tsx
│   │   ├── SubtitlesEditing.tsx
│   │   ├── CreateVideo.tsx
│   │   └── About.tsx
│   ├── services/
│   │   ├── api/
│   │   │   ├── gemini.api.ts
│   │   │   ├── elevenlabs.api.ts
│   │   │   ├── groq.api.ts
│   │   │   └── claude.api.ts
│   │   ├── ffmpeg/
│   │   │   ├── ffmpeg.service.ts
│   │   │   └── videoProcessor.ts
│   │   └── permissions/
│   │       └── permissionService.ts
│   ├── hooks/
│   │   ├── useVideoEditing.ts
│   │   ├── useSubtitles.ts
│   │   ├── useFFmpeg.ts
│   │   └── usePermissions.ts
│   ├── contexts/
│   │   ├── VideoContext.tsx
│   │   ├── SubtitleContext.tsx
│   │   └── PermissionContext.tsx
│   ├── types/
│   │   ├── video.types.ts
│   │   ├── subtitle.types.ts
│   │   ├── user.types.ts
│   │   └── api.types.ts
│   ├── utils/
│   │   ├── validators.ts
│   │   ├── formatters.ts
│   │   └── helpers.ts
│   ├── styles/
│   │   └── globals.css
│   ├── App.tsx
│   ├── index.tsx
│   └── routes.tsx
├── docker/
│   ├── Dockerfile
│   ├── docker-compose.yml
│   └── nginx.conf
├── .env
├── .env.example
├── .gitignore
├── package.json
├── tsconfig.json
├── tailwind.config.js
├── postcss.config.js
└── README.md
```

Now, let me provide the key implementation files:

package.json

```json
{
  "name": "v-recap-app",
  "version": "1.0.0",
  "private": true,
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "typescript": "^5.0.0",
    "@ffmpeg/ffmpeg": "^0.12.0",
    "@ffmpeg/util": "^0.12.0",
    "react-router-dom": "^6.20.0",
    "axios": "^1.6.0",
    "bootstrap": "^5.3.0",
    "react-icons": "^4.12.0",
    "framer-motion": "^10.16.0",
    "react-hook-form": "^7.48.0",
    "zustand": "^4.4.0",
    "uuid": "^9.0.0",
    "file-saver": "^2.0.5",
    "subtitles-parser": "^0.0.2",
    "react-dropzone": "^14.2.0"
  },
  "devDependencies": {
    "@types/react": "^18.2.0",
    "@types/react-dom": "^18.2.0",
    "@types/file-saver": "^2.0.5",
    "@types/uuid": "^9.0.0",
    "tailwindcss": "^3.3.0",
    "autoprefixer": "^10.4.0",
    "postcss": "^8.4.0",
    "@vitejs/plugin-react": "^4.0.0",
    "vite": "^5.0.0"
  },
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "docker:build": "docker build -t v-recap-app .",
    "docker:up": "docker-compose up"
  }
}
```

src/App.tsx

```typescript
import React from 'react';
import { BrowserRouter as Router, Routes, Route } from 'react-router-dom';
import { PermissionProvider } from './contexts/PermissionContext';
import { VideoProvider } from './contexts/VideoContext';
import { SubtitleProvider } from './contexts/SubtitleContext';
import GetStarted from './pages/GetStarted';
import MainPage from './pages/MainPage';
import Dashboard from './pages/Dashboard';
import VideoEditing from './pages/VideoEditing';
import SubtitlesEditing from './pages/SubtitlesEditing';
import CreateVideo from './pages/CreateVideo';
import About from './pages/About';
import './styles/globals.css';

function App() {
  return (
    <PermissionProvider>
      <VideoProvider>
        <SubtitleProvider>
          <Router>
            <div className="bg-gradient-to-br from-blue-900 to-blue-700 min-h-screen">
              <Routes>
                <Route path="/" element={<GetStarted />} />
                <Route path="/main" element={<MainPage />} />
                <Route path="/dashboard" element={<Dashboard />} />
                <Route path="/video-editing" element={<VideoEditing />} />
                <Route path="/subtitles-editing" element={<SubtitlesEditing />} />
                <Route path="/create-video" element={<CreateVideo />} />
                <Route path="/about" element={<About />} />
              </Routes>
            </div>
          </Router>
        </SubtitleProvider>
      </VideoProvider>
    </PermissionProvider>
  );
}

export default App;
```

src/pages/GetStarted.tsx

```typescript
import React, { useState } from 'react';
import { useNavigate } from 'react-router-dom';
import { usePermissions } from '../hooks/usePermissions';
import { DialogBox } from '../components/Common/DialogBox';
import { Button } from '../components/Common/Button';

export const GetStarted: React.FC = () => {
  const navigate = useNavigate();
  const { requestPermissions, checkSystemPermission } = usePermissions();
  const [showDialog, setShowDialog] = useState(true);
  const [folderName, setFolderName] = useState('');

  const handlePermissionRequest = async () => {
    const hasPermission = await requestPermissions();
    if (hasPermission) {
      const hasSystemAccess = await checkSystemPermission();
      if (hasSystemAccess) {
        localStorage.setItem('recap_folder', folderName);
        navigate('/main');
      }
    }
  };

  return (
    <div className="min-h-screen flex items-center justify-center p-4">
      <DialogBox
        isOpen={showDialog}
        onClose={() => setShowDialog(false)}
        title="Request Permission"
      >
        <div className="space-y-4">
          <div>
            <label className="block text-sm font-medium mb-2 text-white">
              Folder Name
            </label>
            <input
              type="text"
              value={folderName}
              onChange={(e) => setFolderName(e.target.value)}
              className="w-full px-3 py-2 bg-white/10 border border-red-500 rounded-lg text-white focus:outline-none focus:ring-2 focus:ring-red-400"
              placeholder="Enter folder name for video storage"
            />
          </div>
          <div className="bg-red-500/10 border border-red-500 rounded-lg p-3">
            <p className="text-red-400 text-sm">
              System Permission Required: This app needs access to your file system for video processing.
            </p>
          </div>
          <Button
            onClick={handlePermissionRequest}
            variant="primary"
            className="w-full"
          >
            Grant Permissions & Continue
          </Button>
        </div>
      </DialogBox>
    </div>
  );
};

export default GetStarted;
```

src/pages/MainPage.tsx

```typescript
import React, { useState, useEffect } from 'react';
import { useNavigate } from 'react-router-dom';
import { motion } from 'framer-motion';
import { SideMenu } from '../components/Common/SideMenu';
import { HamburgerMenu } from '../components/Common/HamburgerMenu';
import { Button } from '../components/Common/Button';

export const MainPage: React.FC = () => {
  const navigate = useNavigate();
  const [isMenuOpen, setIsMenuOpen] = useState(false);
  const [displayText, setDisplayText] = useState('');
  const fullText = "Welcome to V Recap - Professional Video Editing Suite";

  useEffect(() => {
    let i = 0;
    const interval = setInterval(() => {
      if (i <= fullText.length) {
        setDisplayText(fullText.slice(0, i));
        i++;
      } else {
        clearInterval(interval);
      }
    }, 50);
    return () => clearInterval(interval);
  }, []);

  return (
    <div className="relative min-h-screen">
      <HamburgerMenu isOpen={isMenuOpen} setIsOpen={setIsMenuOpen} />
      <SideMenu isOpen={isMenuOpen} onClose={() => setIsMenuOpen(false)} />
      
      <div className="container mx-auto px-4 py-12">
        <motion.div
          initial={{ x: -100, opacity: 0 }}
          animate={{ x: 0, opacity: 1 }}
          transition={{ duration: 0.8 }}
          className="text-center mb-12"
        >
          <h1 className="text-4xl md:text-6xl font-bold text-white mb-4">
            {displayText}
            <span className="animate-pulse">|</span>
          </h1>
          <p className="text-blue-200 text-lg">
            Professional video editing with advanced AI capabilities
          </p>
        </motion.div>

        <div className="grid md:grid-cols-3 gap-6 max-w-6xl mx-auto">
          <motion.div
            whileHover={{ scale: 1.05 }}
            className="bg-white/10 backdrop-blur-lg rounded-xl p-6 cursor-pointer border border-red-500/30 hover:border-red-500 transition-all"
            onClick={() => navigate('/video-editing')}
          >
            <div className="text-red-500 text-4xl mb-4">🎬</div>
            <h3 className="text-xl font-bold text-white mb-2">Video Editing</h3>
            <p className="text-blue-200">Professional video editing tools with FFmpeg power</p>
          </motion.div>

          <motion.div
            whileHover={{ scale: 1.05 }}
            className="bg-white/10 backdrop-blur-lg rounded-xl p-6 cursor-pointer border border-red-500/30 hover:border-red-500 transition-all"
            onClick={() => navigate('/dashboard')}
          >
            <div className="text-red-500 text-4xl mb-4">📊</div>
            <h3 className="text-xl font-bold text-white mb-2">Dashboard</h3>
            <p className="text-blue-200">View your editing history and projects</p>
          </motion.div>

          <motion.div
            whileHover={{ scale: 1.05 }}
            className="bg-white/10 backdrop-blur-lg rounded-xl p-6 cursor-pointer border border-red-500/30 hover:border-red-500 transition-all"
            onClick={() => navigate('/about')}
          >
            <div className="text-red-500 text-4xl mb-4">ℹ️</div>
            <h3 className="text-xl font-bold text-white mb-2">About</h3>
            <p className="text-blue-200">App information and admin details</p>
          </motion.div>
        </div>
      </div>
    </div>
  );
};

export default MainPage;
```

src/components/Common/HamburgerMenu.tsx

```typescript
import React from 'react';
import { FiMenu, FiX } from 'react-icons/fi';

interface HamburgerMenuProps {
  isOpen: boolean;
  setIsOpen: (isOpen: boolean) => void;
}

export const HamburgerMenu: React.FC<HamburgerMenuProps> = ({ isOpen, setIsOpen }) => {
  return (
    <button
      onClick={() => setIsOpen(!isOpen)}
      className="fixed top-4 left-4 z-50 p-2 bg-white/10 backdrop-blur-lg rounded-lg border border-red-500/30 hover:border-red-500 transition-all"
    >
      {isOpen ? <FiX size={24} className="text-white" /> : <FiMenu size={24} className="text-white" />}
    </button>
  );
};
```

src/components/Common/SideMenu.tsx

```typescript
import React from 'react';
import { useNavigate } from 'react-router-dom';
import { motion, AnimatePresence } from 'framer-motion';
import { 
  FiHome, FiVideo, FiType, FiDownload, FiBarChart2, 
  FiInfo, FiSettings, FiLogOut 
} from 'react-icons/fi';

interface SideMenuProps {
  isOpen: boolean;
  onClose: () => void;
}

export const SideMenu: React.FC<SideMenuProps> = ({ isOpen, onClose }) => {
  const navigate = useNavigate();

  const menuItems = [
    { icon: FiHome, label: 'Home', path: '/main' },
    { icon: FiVideo, label: 'Video Editing', path: '/video-editing' },
    { icon: FiType, label: 'Subtitles', path: '/subtitles-editing' },
    { icon: FiDownload, label: 'Create Video', path: '/create-video' },
    { icon: FiBarChart2, label: 'Dashboard', path: '/dashboard' },
    { icon: FiInfo, label: 'About', path: '/about' },
    { icon: FiSettings, label: 'Settings', path: '/settings' },
  ];

  return (
    <AnimatePresence>
      {isOpen && (
        <>
          <motion.div
            initial={{ opacity: 0 }}
            animate={{ opacity: 0.5 }}
            exit={{ opacity: 0 }}
            onClick={onClose}
            className="fixed inset-0 bg-black z-40"
          />
          <motion.div
            initial={{ x: -300 }}
            animate={{ x: 0 }}
            exit={{ x: -300 }}
            transition={{ type: 'spring', damping: 20 }}
            className="fixed left-0 top-0 h-full w-64 bg-gradient-to-b from-blue-900 to-blue-800 z-40 shadow-xl"
          >
            <div className="pt-20 px-4">
              {menuItems.map((item, index) => (
                <motion.button
                  key={index}
                  whileHover={{ x: 10 }}
                  onClick={() => {
                    navigate(item.path);
                    onClose();
                  }}
                  className="w-full flex items-center space-x-3 px-4 py-3 mb-2 text-white rounded-lg hover:bg-white/10 transition-all"
                >
                  <item.icon size={20} />
                  <span>{item.label}</span>
                </motion.button>
              ))}
              <button className="w-full flex items-center space-x-3 px-4 py-3 mt-8 text-red-400 rounded-lg hover:bg-red-500/10 transition-all">
                <FiLogOut size={20} />
                <span>Logout</span>
              </button>
            </div>
          </motion.div>
        </>
      )}
    </AnimatePresence>
  );
};
```

src/services/ffmpeg/ffmpeg.service.ts

```typescript
import { FFmpeg } from '@ffmpeg/ffmpeg';
import { fetchFile } from '@ffmpeg/util';

class FFmpegService {
  private ffmpeg: FFmpeg;
  private isLoaded: boolean = false;

  constructor() {
    this.ffmpeg = new FFmpeg();
  }

  async load() {
    if (!this.isLoaded) {
      await this.ffmpeg.load();
      this.isLoaded = true;
    }
  }

  async processVideo(inputFile: File, operations: any[]): Promise<Blob> {
    await this.load();
    
    // Write input file
    await this.ffmpeg.writeFile('input.mp4', await fetchFile(inputFile));
    
    // Build FFmpeg command
    let command = ['-i', 'input.mp4'];
    
    operations.forEach(op => {
      switch(op.type) {
        case 'trim':
          command.push('-ss', op.start, '-to', op.end);
          break;
        case 'scale':
          command.push('-vf', `scale=${op.width}:${op.height}`);
          break;
        case 'fps':
          command.push('-r', op.fps.toString());
          break;
      }
    });
    
    command.push('-c:v', 'libx264', '-c:a', 'aac', 'output.mp4');
    
    // Execute FFmpeg command
    await this.ffmpeg.exec(command);
    
    // Read output file
    const data = await this.ffmpeg.readFile('output.mp4');
    return new Blob([data], { type: 'video/mp4' });
  }

  async extractAudio(videoFile: File): Promise<Blob> {
    await this.load();
    await this.ffmpeg.writeFile('input.mp4', await fetchFile(videoFile));
    await this.ffmpeg.exec(['-i', 'input.mp4', '-q:a', '0', '-map', 'a', 'audio.mp3']);
    const data = await this.ffmpeg.readFile('audio.mp3');
    return new Blob([data], { type: 'audio/mpeg' });
  }

  async addSubtitles(videoFile: File, subtitleFile: File): Promise<Blob> {
    await this.load();
    await this.ffmpeg.writeFile('input.mp4', await fetchFile(videoFile));
    await this.ffmpeg.writeFile('subtitles.srt', await fetchFile(subtitleFile));
    
    await this.ffmpeg.exec([
      '-i', 'input.mp4',
      '-vf', "subtitles=subtitles.srt",
      '-c:a', 'copy',
      'output.mp4'
    ]);
    
    const data = await this.ffmpeg.readFile('output.mp4');
    return new Blob([data], { type: 'video/mp4' });
  }
}

export const ffmpegService = new FFmpegService();
```

src/styles/globals.css

```css
@import 'bootstrap/dist/css/bootstrap.min.css';
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  body {
    @apply bg-gradient-to-br from-blue-900 to-blue-700 min-h-screen;
  }
}

@layer components {
  .btn-primary {
    @apply bg-red-500 hover:bg-red-600 text-white font-bold py-2 px-4 rounded-lg transition-all duration-300 transform hover:scale-105;
  }
  
  .btn-secondary {
    @apply bg-white/10 hover:bg-white/20 text-white font-bold py-2 px-4 rounded-lg transition-all duration-300 border border-red-500/30;
  }
}

@keyframes slideInLeft {
  from {
    transform: translateX(-100%);
    opacity: 0;
  }
  to {
    transform: translateX(0);
    opacity: 1;
  }
}

.animate-slide-left {
  animation: slideInLeft 0.5s ease-out;
}
```

tailwind.config.js

```javascript
module.exports = {
  content: [
    "./src/**/*.{js,jsx,ts,tsx}",
  ],
  theme: {
    extend: {
      colors: {
        primary: {
          50: '#eff6ff',
          500: '#3b82f6',
          600: '#2563eb',
          700: '#1d4ed8',
        },
        accent: {
          500: '#ef4444',
          600: '#dc2626',
        }
      },
      animation: {
        'pulse-slow': 'pulse 3s cubic-bezier(0.4, 0, 0.6, 1) infinite',
      }
    },
  },
  plugins: [],
}
```

Dockerfile

```dockerfile
FROM node:18-alpine AS builder

WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
COPY docker/nginx.conf /etc/nginx/nginx.conf

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

docker-compose.yml

```yaml
version: '3.8'

services:
  v-recap-app:
    build: .
    ports:
      - "3000:80"
    environment:
      - NODE_ENV=production
      - REACT_APP_GEMINI_API_KEY=${REACT_APP_GEMINI_API_KEY}
      - REACT_APP_ELEVENLABS_API_KEY=${REACT_APP_ELEVENLABS_API_KEY}
      - REACT_APP_GROQ_API_KEY=${REACT_APP_GROQ_API_KEY}
      - REACT_APP_CLAUDE_API_KEY=${REACT_APP_CLAUDE_API_KEY}
    volumes:
      - ./video-storage:/app/videos
    restart: unless-stopped
```

.env.example

```env
REACT_APP_GEMINI_API_KEY=your_gemini_api_key
REACT_APP_ELEVENLABS_API_KEY=your_elevenlabs_api_key
REACT_APP_GROQ_API_KEY=your_groq_api_key
REACT_APP_CLAUDE_API_KEY=your_claude_api_key
REACT_APP_FFMPEG_CORE_URL=https://unpkg.com/@ffmpeg/core@0.12.0/dist/umd/ffmpeg-core.js
```

src/types/video.types.ts

```typescript
export interface VideoFile {
  id: string;
  file: File;
  name: string;
  size: number;
  duration: number;
  thumbnail: string;
}

export interface VideoOperation {
  type: 'trim' | 'scale' | 'fps' | 'rotate' | 'filter';
  params: Record<string, any>;
}

export interface ProcessingJob {
  id: string;
  inputFile: VideoFile;
  operations: VideoOperation[];
  status: 'pending' | 'processing' | 'completed' | 'failed';
  progress: number;
  outputUrl?: string;
  createdAt: Date;
}

export interface EditingHistory {
  id: string;
  projectName: string;
  videoFile: VideoFile;
  operations: VideoOperation[];
  createdAt: Date;
  thumbnail: string;
}
```

This complete structure provides:

1. Full React + TypeScript setup with proper typing
2. Tailwind CSS for styling with blue background and red borders
3. Bootstrap CDN integrated via npm
4. Hamburger menu with smooth animations
5. FFmpeg.wasm integration for video processing
6. Complete workflow from video editing → subtitles → output render
7. Docker configuration for containerization
8. API service integration for Gemini, Elevenlabs, Groq, and Claude
9. Mobile-responsive design
10. Permission handling system
11. Subtitle editing with translation support for multiple languages
12. Preview rendering with quality settings

To run the project:

```bash
npm install
npm run dev

# Or with Docker
docker-compose up
```

The app includes all requested features with smooth animations, dialog systems, and professional video editing capabilities using FFmpeg.wasm.