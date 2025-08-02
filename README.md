# Voice Assistant - Offline AI

A production-ready Progressive Web App (PWA) that provides offline voice interaction capabilities with local speech-to-text, OpenAI integration, and local text-to-speech synthesis.

## 🚀 Features

- **Offline-First Architecture**: Works completely offline after initial load (except OpenAI API calls)
- **Local Speech-to-Text**: Whisper.cpp WASM implementation in Web Worker
- **OpenAI Integration**: GPT-3.5-turbo for intelligent responses
- **Local Text-to-Speech**: ONNX-based TTS with Web Speech API fallback
- **Real-time Audio Processing**: Live waveform visualization and audio streaming
- **Performance Monitoring**: Real-time latency tracking with target < 1.2s
- **Progressive Web App**: Installable with service worker caching
- **Responsive Design**: Works seamlessly on desktop and mobile

## 🏗️ Architecture

### Pipeline Flow
1. **Audio Recording** → Real-time microphone capture
2. **STT Processing** → Whisper WASM in Web Worker
3. **LLM Integration** → OpenAI Chat Completion API
4. **TTS Synthesis** → Local ONNX model or Web Speech API
5. **Audio Playback** → Immediate audio output

### Key Components
- **Service Worker**: Precaches Whisper WASM and TTS models
- **Web Workers**: Isolated processing for STT and TTS
- **Audio Pipeline**: Real-time audio streaming and processing
- **Performance Monitor**: Latency tracking and optimization

## 🛠️ Setup

### Prerequisites
- Node.js 18+ 
- OpenAI API key

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd voice-assistant
```

2. Install dependencies:
```bash
npm install
```

3. Configure environment variables:
```bash
cp .env.local.example .env.local
# Add your OpenAI API key to .env.local
```

4. Start the development server:
```bash
npm run dev
```

5. Open [http://localhost:3000](http://localhost:3000) in your browser

## 📱 PWA Installation

1. Visit the app in a compatible browser
2. Look for the "Install" prompt or use browser's "Add to Home Screen"
3. The app will be cached for offline use

## 🎯 Performance Targets

- **STT Latency**: < 300ms
- **API Latency**: < 500ms  
- **TTS Latency**: < 400ms
- **Total Response Time**: < 1.2s

## 🔧 Production Deployment

### Model Files Required
For production deployment, you'll need to host these model files:

1. **Whisper Model**: 
   - Download from [Whisper.cpp releases](https://github.com/ggerganov/whisper.cpp)
   - Place in `public/models/whisper-base.wasm`

2. **TTS Model**:
   - Use ONNX-compatible TTS model (e.g., Coqui TTS)
   - Place in `public/models/tts-model.onnx`

### Environment Variables
```bash
OPENAI_API_KEY=your_api_key_here
NEXT_PUBLIC_APP_URL=https://your-domain.com
```

### Build and Deploy
```bash
npm run build
npm start
```

## 🧪 Development

### Worker Development
- STT Worker: `public/workers/whisper-worker.js`
- TTS Worker: `public/workers/tts-worker.js`

### Testing Offline Mode
1. Load the app once with internet
2. Go offline (or disable network in DevTools)
3. Refresh the page - it should load from cache
4. Voice recognition and TTS should work offline
5. Only OpenAI API calls require internet

## 📊 Performance Monitoring

The app includes built-in performance monitoring:
- Real-time latency display
- Component-wise timing breakdown
- Performance rating system
- Target achievement tracking

## 🔍 Browser Support

- **Chrome/Edge**: Full support including installation
- **Firefox**: Core functionality (limited PWA features)
- **Safari**: Core functionality (limited Web Workers)

## 🚨 Known Limitations

1. **Model Sizes**: Large WASM files may take time to load initially
2. **Safari Compatibility**: Limited Web Worker support for WASM
3. **Mobile Performance**: May vary based on device capabilities
4. **Network Dependency**: OpenAI API calls require internet connection

## 📈 Future Enhancements

- [ ] On-device LLM integration (WebLLM)
- [ ] Voice cloning capabilities
- [ ] Multi-language support
- [ ] Conversation history
- [ ] Voice activity detection improvements
- [ ] WebRTC for real-time communication

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

MIT License - see LICENSE file for details

## 🙏 Acknowledgments

- [Whisper.cpp](https://github.com/ggerganov/whisper.cpp) for WASM STT
- [ONNX Runtime](https://onnxruntime.ai/) for TTS inference
- [OpenAI](https://openai.com/) for language model capabilities
- [Next.js](https://nextjs.org/) for the framework
- [Tailwind CSS](https://tailwindcss.com/) for styling

---

**Demo Video**: [Recording showing offline capabilities and performance metrics]
**Live Demo**: [Your deployed URL]
**GitHub**: [Repository URL]# Assignment
