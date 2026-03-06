# Rawscribe

AI content that sounds exactly like you.

## Pages

| URL | File |
|-----|------|
| `/` | Landing page |
| `/app` | The writing studio |
| `/onboarding` | Voice setup |
| `/login` | Log in |
| `/signup` | Create account |
| `/reset` | Password reset |

## Stack

- Pure HTML, CSS, JavaScript — no framework, no build step
- [OpenRouter](https://openrouter.ai) for AI model access
- [Supabase](https://supabase.com) for authentication
- [Vercel](https://vercel.com) for hosting

## Deployment

Push to `main` branch. Vercel deploys automatically.

## API Key

Set your OpenRouter API key in the app's Settings tab, or hardcode it in `/public/app/index.html` for testing.

## Local Development

Just open any HTML file directly in Chrome. No build step needed.
