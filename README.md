# KrishiSahay - AI-Powered Agriculture Assistance

KrishiSahay is a comprehensive agriculture assistance platform for Indian farmers, featuring both web and mobile applications with real-time and offline capabilities.

## Features

- **AI Chatbot**: Ask farming questions in 5 languages
- **Weather Forecast**: Real-time weather with 5-day forecast
- **Crop Prices**: Latest market prices with profit calculator
- **Pest Detection**: Image-based disease detection
- **Government Schemes**: Information about farmer welfare schemes
- **Voice Assistant**: Speech-to-text and text-to-speech support
- **Offline Mode**: Works without internet using cached data
- **Multilingual**: English, Hindi, Telugu, Tamil, Kannada

## Project Structure

```
krishisahay/
├── backend/          # FastAPI Python backend
├── web/              # React TypeScript web app
├── mobile/           # Flutter mobile app
└── shared/           # Shared resources
```

## Quick Start

### 1. Backend Setup

```bash
cd backend

# Create virtual environment
python -m venv venv

# Activate virtual environment
# Windows:
venv\Scripts\activate
# Linux/Mac:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run the server
uvicorn app.main:app --reload
```

Backend will be available at `http://localhost:8000`

### 2. Web App Setup

```bash
cd web

# Install dependencies
npm install

# Run development server
npm run dev
```

Web app will be available at `http://localhost:3000`

### 3. Mobile App Setup

```bash
cd mobile

# Install dependencies
flutter pub get

# Run on Android
flutter run

# Build APK
flutter build apk
```

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/v1/health` | GET | Health check |
| `/api/v1/mode` | GET | Check online/offline mode |
| `/api/v1/chat` | POST | AI chatbot |
| `/api/v1/weather/{location}` | GET | Weather forecast |
| `/api/v1/prices` | GET | Crop prices |
| `/api/v1/prices/profit-loss` | POST | Profit calculation |
| `/api/v1/pest-detect` | POST | Disease detection |
| `/api/v1/schemes` | GET | Government schemes |
| `/api/v1/voice/tts` | POST | Text to speech |
| `/api/v1/voice/stt` | POST | Speech to text |

## Environment Variables

Create `.env` file in backend directory:

```env
DATABASE_URL=sqlite:///./krishisahay.db
REDIS_URL=redis://localhost:6379/0
OPENWEATHER_API_KEY=your_key
AGMARKNET_API_KEY=your_key
OPENAI_API_KEY=your_key
SECRET_KEY=your-secret-key
```

## Configuration

### Web App

Create `.env` file in web directory:

```env
VITE_API_URL=http://localhost:8000/api/v1
```

### Mobile App

Update API URL in `lib/services/api_service.dart`:

```dart
baseUrl: 'http://YOUR_IP:8000/api/v1',
```

## Deployment

### Backend (Docker)

```bash
cd backend
docker build -t krishisahay-backend .
docker run -p 8000:8000 krishisahay-backend
```

### Web App

```bash
cd web
npm run build
# Deploy dist/ folder to your hosting
```

### Mobile App

```bash
cd mobile
flutter build apk --release
# APK will be in build/app/outputs/flutter-apk/
```

## Technologies Used

### Backend
- FastAPI (Python)
- SQLAlchemy (Database)
- Redis (Caching)
- OpenAI API (AI Chatbot)
- TensorFlow (ML Models)

### Web App
- React 18
- TypeScript
- Tailwind CSS
- Zustand (State Management)
- Vite (Build Tool)

### Mobile App
- Flutter 3.x
- Riverpod (State Management)
- Hive (Local Storage)
- Dio (HTTP Client)

## Offline Strategy

1. **Data Caching**: API responses cached locally
2. **Background Sync**: Sync when connection restored
3. **Fallback Data**: Mock data for offline scenarios
4. **Queue**: Pending requests queued locally

## Supported Languages

- English (en)
- Hindi (hi)
- Telugu (te)
- Tamil (ta)
- Kannada (kn)

## License

MIT License - See LICENSE file for details

## Support

For support, email support@krishisahay.com or join our community forum.