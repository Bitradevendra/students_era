<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Students ERA

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/drive/17FW7E3sEmWCI3WgxO4yZCSK1fm7_V_4_

## Run Locally

**Prerequisites:** Node.js 20+ and npm

1. Install dependencies:
   ```bash
   npm install
   ```
2. Create your local environment file:
   ```bash
   copy .env.example .env.local
   ```
3. Add your Gemini, Firebase, and backend URL values in `.env.local`.
4. Run the app:
   ```bash
   npm run dev
   ```

## Environment

Do not commit `.env.local` or other private key files. Use `.env.example` as the template for every Windows setup.

`VITE_BACKEND_URL` should point to the running backend API, for example `http://localhost:3000` or your own tunnel URL.

## Repository Notes

The `backend/` folder and private environment files are intentionally excluded from this repository.
