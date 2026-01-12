# Bath AI - Advanced AI-Powered Media Translation Platform

![Bath AI Banner](https://img.shields.io/badge/Bath_AI-v1.0.0-blue?style=for-the-badge)
![Next.js](https://img.shields.io/badge/Next.js-15-black?style=for-the-badge&logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5.3-blue?style=for-the-badge&logo=typescript)

Bath AI is a cutting-edge SaaS platform that combines multiple AI technologies to provide comprehensive media processing capabilities:

- **Video-to-Video Translation**: Translate videos to 100+ languages with AI-powered lip-sync
- **Voice Cloning**: Clone any voice with studio-quality fidelity
- **Document AI**: Analyze documents using Perplexity AI with intelligent Q&A
- **Text-to-Speech**: Natural English audio output for document results
- **Video Generation**: Create stunning videos from text using Google Veo 3 technology

## Features

### 1. Video Translation
- Translate videos to any language
- AI-powered lip-sync technology
- Natural voice preservation
- Support for 100+ languages including Spanish, French, German, Japanese, Korean, Chinese, Arabic, Hindi, Portuguese, and Russian

### 2. Voice Cloning
- Clone voices with high fidelity
- Generate speech in cloned voices
- Natural-sounding output
- Fast processing (seconds)
- Powered by ElevenLabs

### 3. Document AI
- Upload and analyze documents (PDF, DOCX, TXT)
- Ask questions about your documents
- Get intelligent summaries
- Powered by Perplexity AI
- Audio output in English via OpenAI TTS

### 4. Video Generation
- Generate videos from text prompts
- Multiple visual styles (Realistic, Cinematic, Animated, Artistic)
- Powered by Google Veo 3 / Stable Video Diffusion
- 4K quality output
- Customizable duration (3-10 seconds)

## Tech Stack

- **Framework**: Next.js 15 with App Router
- **Language**: TypeScript
- **Styling**: Tailwind CSS with custom animations
- **UI Library**: Framer Motion for animations, Lucide React for icons
- **AI Services**:
  - OpenAI (TTS, GPT-4)
  - ElevenLabs (Voice Cloning)
  - Replicate (Video Processing)
  - Perplexity AI (Document Analysis)
  - HeyGen (Video Translation)
  - Google Veo 3 (Video Generation)

## UI Design - 2026 Trends

Bath AI implements the latest 2026 design trends:

- **Glassmorphism**: Frosted glass effects with backdrop blur
- **Gradient Animations**: Dynamic, flowing gradient backgrounds
- **Neumorphism Elements**: Soft shadows and 3D effects
- **Micro-interactions**: Smooth hover states and transitions
- **Dark Mode First**: Beautiful dark theme with neon accents
- **Floating Elements**: Animated background orbs and particles
- **Custom Scrollbars**: Gradient scrollbar styling
- **Responsive Design**: Mobile-first approach

## Getting Started

### Prerequisites

- Node.js 18+ installed
- npm or yarn package manager
- API keys from required services (see below)

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd bath-ai
```

2. Install dependencies:
```bash
npm install
# or
yarn install
```

3. Create `.env` file:
```bash
copy .env.example .env
```

4. Configure your API keys in `.env`:
```env
# OpenAI API (for TTS and general AI features)
OPENAI_API_KEY=sk-...

# ElevenLabs API (for voice cloning)
ELEVENLABS_API_KEY=...

# Replicate API (for video processing and Veo3)
REPLICATE_API_TOKEN=r8_...

# Perplexity AI API (for document AI)
PERPLEXITY_API_KEY=pplx-...

# HeyGen API (for video-to-video translation)
HEYGEN_API_KEY=...

# Optional: Google Cloud (for translation and Veo 3)
GOOGLE_CLOUD_API_KEY=...
GOOGLE_PROJECT_ID=...
```

5. Run the development server:
```bash
npm run dev
# or
yarn dev
```

6. Open [http://localhost:3000](http://localhost:3000) in your browser.

## API Keys Setup

### Required APIs

1. **OpenAI** - Get your API key:
   - Visit: https://platform.openai.com/api-keys
   - Create a new API key
   - Add to `.env` as `OPENAI_API_KEY`

2. **ElevenLabs** - Get your API key:
   - Visit: https://elevenlabs.io/app/settings/api-keys
   - Copy your API key
   - Add to `.env` as `ELEVENLABS_API_KEY`

3. **Replicate** - Get your API token:
   - Visit: https://replicate.com/account/api-tokens
   - Create a new token
   - Add to `.env` as `REPLICATE_API_TOKEN`

4. **Perplexity AI** - Get your API key:
   - Visit: https://www.perplexity.ai/settings/api
   - Generate an API key
   - Add to `.env` as `PERPLEXITY_API_KEY`

5. **HeyGen** - Get your API key:
   - Visit: https://app.heygen.com/settings/api
   - Create an API key
   - Add to `.env` as `HEYGEN_API_KEY`

## Project Structure

```
bath-ai/
├── app/
│   ├── api/                    # API routes
│   │   ├── video-translate/    # Video translation endpoint
│   │   ├── voice-clone/        # Voice cloning endpoint
│   │   ├── document-ai/        # Document AI endpoint
│   │   ├── text-to-speech/     # TTS endpoint
│   │   └── video-generate/     # Video generation endpoint
│   ├── components/             # React components
│   │   ├── VideoTranslateSection.tsx
│   │   ├── VoiceCloneSection.tsx
│   │   ├── DocumentAISection.tsx
│   │   └── VideoGenerateSection.tsx
│   ├── layout.tsx              # Root layout
│   ├── page.tsx                # Home page
│   └── globals.css             # Global styles
├── public/                     # Static assets
├── .env.example                # Environment variables template
├── next.config.js              # Next.js configuration
├── tailwind.config.ts          # Tailwind CSS configuration
├── tsconfig.json               # TypeScript configuration
└── package.json                # Dependencies
```

## Usage Guide

### Video Translation

1. Click on the "Video Translation" tab
2. Upload a video file (MP4, MOV, or AVI)
3. Select your target language from the grid
4. Click "Translate Video"
5. Wait for processing (1-5 minutes depending on video length)
6. Download your translated video with lip-sync

### Voice Cloning

1. Click on the "Voice Cloning" tab
2. Upload an audio sample (minimum 30 seconds, MP3 or WAV)
3. Enter the text you want to be spoken in the cloned voice
4. Click "Clone Voice & Generate Speech"
5. Preview and download the generated audio

### Document AI

1. Click on the "Document AI" tab
2. Upload a document (PDF, DOCX, or TXT)
3. Optionally enter a specific question about the document
4. Click "Analyze with Perplexity AI"
5. Read the AI-generated analysis and sources
6. Click "Speak Result" to hear the answer in English

### Video Generation

1. Click on the "Video Generation" tab
2. Describe your desired video in detail
3. Choose a visual style (Realistic, Cinematic, Animated, Artistic)
4. Select video duration (3-10 seconds)
5. Click "Generate Video with Veo 3"
6. Wait for generation (2-5 minutes)
7. Preview and download your video

## Deployment

### Vercel (Recommended)

1. Push your code to GitHub
2. Import your repository to Vercel
3. Add environment variables in Vercel dashboard
4. Deploy

### Docker

```bash
# Build the Docker image
docker build -t bath-ai .

# Run the container
docker run -p 3000:3000 --env-file .env bath-ai
```

### Other Platforms

Bath AI can be deployed on any platform that supports Next.js:
- Netlify
- AWS Amplify
- Google Cloud Run
- Azure Static Web Apps

## Performance

- **Initial Load**: < 2s (with CDN)
- **Video Translation**: 1-5 minutes per video minute
- **Voice Cloning**: 10-30 seconds
- **Document AI**: 5-15 seconds
- **TTS**: 1-3 seconds
- **Video Generation**: 2-5 minutes

## Browser Support

- Chrome 90+ (Recommended)
- Firefox 88+
- Safari 14+
- Edge 90+

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License.

## Support

For support and questions:
- GitHub Issues: Report bugs or request features
- Email: support@bathai.com

## Roadmap

- [ ] Real-time video translation
- [ ] Multi-speaker voice cloning
- [ ] Video editing capabilities
- [ ] Mobile app (iOS/Android)
- [ ] API rate limiting and usage dashboard
- [ ] User authentication and project management
- [ ] Batch processing
- [ ] Webhook support
- [ ] Custom AI model training

## Acknowledgments

- OpenAI for TTS and GPT models
- ElevenLabs for voice cloning technology
- Replicate for model hosting
- Perplexity AI for document analysis
- HeyGen for video translation
- Google for Veo 3 video generation
- Next.js team for the amazing framework
- Vercel for hosting platform

## Author

Created with AI by Bath AI Team

## Version

Current Version: 1.0.0
Last Updated: 2026-01-10

---

Made with AI and deployed with cutting-edge technology trends of 2026.
#   N e w c o d e  
 #   N e w c o d e  
 #   N e w c o d e  
 