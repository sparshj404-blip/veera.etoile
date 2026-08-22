Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/ed85d009-1006-44a6-a790-d5ee64b093ac

Run Locally

Prerequisites: Node.js

Install dependencies: npm install
Set the GEMINI_API_KEY in .env.local to your Gemini API key
Run the app: npm run dev

This confirms the project was exported from Google AI Studio — that also explains why bun.lock was there instead of package-lock.json (AI Studio's environment uses Bun), while the deploy workflow assumed npm.

Note: .env.local isn't included in the zip (it's git-ignored, as it should be — it holds your secret API key). If you want npm run dev to work locally with the AI features, you'll need to create that file yourself with your GEMINI_API_KEY. For the GitHub Pages deployment itself, this key isn't needed since Pages only serves the static frontend — the AI/admin/backend API routes won't function there anyway (as GITHUB_PAGES.md notes).

Let me know if you'd like me to also show GITHUB_PAGES.md or .env.example.
