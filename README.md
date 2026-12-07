# FitView (핏뷰) · AI Mock Interview Coach

A free, Korean-language mock interview coach for students. Paste in your cover letter and portfolio, practice a face-to-face interview with follow-up questions built from your own experience, and get a report that explains every deduction.

**Try it (no sign-up, trial mode):** https://fitview-myunsu3.netlify.app/

![FitView landing page](docs/screenshot.jpg)

## What it does

1. **Portfolio analysis and company suggestions.** Reads the roles, skills and results in your documents and suggests jobs, tasks and companies that fit, plus expected interview questions.
2. **Follow-up question interview.** Asks questions based on your cover letter and portfolio, then digs deeper based on what you actually answer.
3. **Report with reasons.** Language score (logic and specifics, job fit) plus delivery reference scores (gaze, posture, voice, attire). Every deduction comes with the timestamp and the reason, and an improved example answer.

- 3 pressure levels: Jobdori (the coach character) with hints, Jobdori with an interviewer voice, and a realistic virtual interviewer with time limits and pressure questions.
- 3 formats: 1:1, panel, and group with virtual candidates.

## Principles

- **Appearance is never scored.** Face shape, body, skin, gender and age are excluded, and the vision prompt explicitly forbids mentioning them.
- **Recording is off by default.** If you turn it on, the video stays in your own browser and is never uploaded.
- **Only scores are stored.** Raw video, audio, captured frames and answer text are not saved on the server.
- **Passwords are hashed with a salt.** Plain passwords are never stored.
- **Scores are practice references,** not a prediction of getting hired.

## How it works

FitView is a Google Apps Script web app.

| File | Role |
| --- | --- |
| `apps-script/Code.gs` | Server logic: portfolio analysis, next-question generation, grading, score history (Google Sheets), sign-up/sign-in, optional voice |
| `apps-script/index.html` | The whole front end (UI, interview flow, in-browser camera/mic checks, rule-based trial engine) |
| `apps-script/clip_b.html`, `clip_p.html` | Interviewer character video clips (base64) |

- AI analysis, follow-up questions and grading call the **Claude API** (Anthropic Messages API).
- If `ANTHROPIC_API_KEY` is not set, the front end falls back to a **rule-based trial engine**, which is what the Netlify mirror uses.
- Interviewer voices use ElevenLabs if `ELEVENLABS_API_KEY` is set, otherwise the browser's built-in speech. Interviewer videos were made with HeyGen.

## Run your own copy

1. Create a new Apps Script project at https://script.google.com.
2. Add the files from `apps-script/` (`Code.gs`, and HTML files named `index`, `clip_b`, `clip_p`).
3. In **Project Settings > Script properties**, add:
   - `ANTHROPIC_API_KEY` (required for AI mode)
   - `FITVIEW_MODEL` (optional, model ID override)
   - `ELEVENLABS_API_KEY` (optional, interviewer voices)
   - `FITVIEW_SHEET_ID` is created automatically on the first save.
4. **Deploy > New deployment > Web app.**

## Roadmap

- Move from a single Apps Script file to a modular codebase with tests
- Tests that lock in the privacy rules (no appearance scoring, local-only recording)
- Publish the interview prompts and scoring rubric as standalone, reusable files
- English docs and support for other languages

## Background

Built by a 6-person student team for Changwon Moonsung University's Generative AI Career Skills contest (November 2026). Planning and screen design were done by the team, and the implementation was built with Claude as a coding assistant.

---

## 한국어 소개

내 자소서와 포트폴리오로 실전 면접을 미리 연습하는 무료 AI 모의면접 코칭 서비스입니다. 포트폴리오 분석과 기업 추천, 내 답변에 따라 이어지는 꼬리질문 면접, 감점마다 시점과 이유를 보여주는 리포트를 제공합니다.

- 얼굴 생김새 · 체형 · 피부 · 성별 · 나이는 평가하지 않습니다.
- 녹화는 켰을 때만 하고, 이 기기의 브라우저 안에만 저장합니다.
- 서버에는 점수만 남기고 영상 · 음성 · 답변 원문은 저장하지 않습니다.

체험하기: https://fitview-myunsu3.netlify.app/
