# MyFitnessAgents for Gemini CLI

Connect your [MyFitnessAgents](https://myfitnessagents.app) account to Gemini CLI to ask about and log your training and nutrition from the terminal.

MyFitnessAgents is a mobile app for Android and iPhone. Create your account in the app first; this extension signs in with the same email and password or Google account.

## Install

```bash
gemini extensions install https://github.com/shipeasecommerce/myfitnessagents-gemini-extension
```

Then start Gemini CLI and sign in once:

```
/mcp auth myfitnessagents
```

A browser window opens our sign-in page. Sign in, choose whether Gemini may also log entries for you, and click Allow.

## What you can do

- "What workouts did I do in the last 7 days?"
- "What is my current training plan and my daily macro targets?"
- "Log my lunch: grilled chicken with rice, 650 calories, 45 g protein, 70 g carbs, 15 g fat."
- "I just finished bench press 3x8 at 80 kg and pull-ups 3x10. Log it."
- "How much protein have I eaten today compared to my target?"

Read tools: profile, plan, workouts, meals, hydration, sleep, body metrics, supplements, recipes.
Log tools: meals, workouts, water, sleep, body weight (only if you allow logging when you sign in).

## Privacy

MyFitnessAgents is a fitness and nutrition tracking app. It does not store medical records or provide medical advice. You can disconnect at any time in the app under Settings, Connected assistants.

- Server: `https://mcp.myfitnessagents.app/mcp` (OAuth 2.1 with PKCE)
- Privacy policy: https://myfitnessagents.app/privacy
- Terms: https://myfitnessagents.app/terms
- Support: https://myfitnessagents.app/ai

© Shipease, Inc.
