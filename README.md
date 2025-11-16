# AI Neon Image Generator (Super-ready)

## Quick start (local)

1. Install client dependencies
   ```
   cd client
   npm install
   ```

2. Install server dependencies
   ```
   cd ../server
   npm install
   ```

3. Set OpenAI API key (server)
   - macOS / Linux:
     ```
     export OPENAI_API_KEY="YOUR_KEY"
     ```
   - Windows PowerShell:
     ```
     $env:OPENAI_API_KEY="YOUR_KEY"
     ```

4. Run server
   ```
   cd server
   npm start
   ```

5. Run client (in new terminal)
   ```
   cd client
   npm run dev
   ```

6. Open browser:
   - Frontend: http://localhost:5173
   - Backend: http://localhost:3000

## Deploy tips
- Backend: Render.com (add OPENAI_API_KEY as environment variable)
- Frontend: Vercel (set VITE_API_URL environment variable to your backend URL)

