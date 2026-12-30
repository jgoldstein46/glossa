# Glossa

A web app that turns a topic and a language into a short audio course with quizzes.

<!-- SCREENSHOT: module player or quiz page -->

## What it does

- Generates a five-section module from a title and language
- Narrates each section
- Quizzes you by multiple choice and spoken (or typed) answers, with feedback on the open-ended ones
- Saves progress and ends with a recap

## How it works

Next.js, TypeScript and Supabase (Postgres, auth, storage, realtime). OpenAI writes the modules and grades answers. ElevenLabs handles narration and transcription.

## Credits

Started as a group hackathon project, [flowgladhack_tutor](https://github.com/rirachii/flowgladhack_tutor), with Rohan Mishra and Michelle Weng. This fork is my continued version.

I built the module dashboard and player, voice input, recap page, live generation status, create-module dialog, API ownership checks and generation tests.

## Run it

1. `pnpm install`
2. In a new Supabase project:
   - Run the files in `supabase/migrations` in order
   - Enable email sign-in, and Google too if you want it (add `/auth/callback` on your site URL as a redirect URL)
   - For narration, create a `glossa-modules` storage bucket. Signed-in users need policies to upload, replace and read files in it, and module owners need an `UPDATE` policy on `sections`. The migrations don't add these yet; without them modules still work, but have no audio.
3. In `.env.local`, set `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `OPENAI_API_KEY` and `ELEVENLABS_API_KEY`. Optional: `NEXT_PUBLIC_SITE_URL` (Google sign-in redirect, defaults to `http://localhost:3000`) and `SUPABASE_SERVICE_ROLE_KEY` (only used by some files in `scripts/`)
4. `pnpm dev`

Tests: `pnpm test`
