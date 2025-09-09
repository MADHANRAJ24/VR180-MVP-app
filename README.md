# VR180 Immersive Video Converter

## Backend
1. Go to `backend/`
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run server:
   ```bash
   uvicorn main:app --reload --port 8000
   ```

## Frontend
1. Go to `frontend/`
2. Create React app setup:
   ```bash
   npx create-react-app .
   npm install aframe
   ```
3. Run:
   ```bash
   npm start
   ```

Then open `http://localhost:3000` in your browser.
