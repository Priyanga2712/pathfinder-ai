# pathfinder-ai
PathFinder AI is an AI-powered career development platform for students. It takes a student's year, branch, interests, skills, target role and weekly study time, then generates personalised career paths, a skill assessment, skill gaps, a week-by-week roadmap. Students tick off tasks on a progress dashboard, and the AI rebuilds the remaining plan.

## Demo
- Demo video: https://drive.google.com/file/d/1HI24xT3r5-oSUt6KSYTvlPbWQGVtZ409/view?usp=drivesdk
- Live app: https://github.com/Priyanga2712/pathfinder-ai
- Note: The demo video uses the built-in sample data. Live AI generation works by pasting a Gemini or Hugging Face API key.

## Problem
Students often don't know which career to pick, what skills they lack, or what to do next. Advice is generic and scattered.

## Solution
PathFinder AI turns a student's profile into a personalised, actionable plan.

## Features
- Onboarding: year, branch, interests, skills, goal, hours per week
- Career path recommendations (works even if the student is "not sure")
- Skill assessment and AI skill gap analysis
- Personalised week-by-week roadmap built around available time
- Project recommendations for the student's level
- Interview preparation tips
- Progress dashboard with task tracking
- Adaptive plan: the AI rebuilds the remaining roadmap when the student falls behind or has new time

## Tech Stack
- HTML, CSS, JavaScript (single file, no build step)
- Browser localStorage for saving progress

## AI Tools and Services Used
- Google Gemini API (gemini-3.8-flash) or Hugging Face Inference Providers (gpt-oss-120b), chosen by the key the user pastes
- Claude (Anthropic) was used as a coding assistant

## How to Run
1. Download or clone this repo.
2. Open index-24.html in Chrome.
3. Tap "Try with sample data" to see the app without a key, or paste your own Gemini or Hugging Face API key and tap "Build my plan".

The API key is typed in by the user, kept in the browser tab only, and never stored in this repo.

## Author
Priyanga R 
