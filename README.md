# Lab01Ex2 - Groq Sentiment Analysis (Android)

This app analyzes user text sentiment using Groq API (`llama-3.1-8b-instant`) and updates the UI with:
- Sentiment category: `happy`, `sad`, or `neutral`
- Sentiment score: float from `0` to `1`
- Background color + sentiment icon based on the result

## Tech Stack
- Kotlin
- XML layouts + View Binding
- OkHttp (Groq REST API call)
- Material Components

## Quick setup for beginners

1. Open this project in Android Studio.
2. Wait for **Gradle Sync** to finish.
3. Open `local.properties` (root project) and add:

```properties
API_GROQ=YOUR_REAL_GROQ_API_KEY
```

4. Build and run.

## API key sources (priority)

App reads key in this order:
1. `local.properties` -> `API_GROQ` or `GROQ_API_KEY`
2. `.env` -> `API_GROQ` or `GROQ_API_KEY`
3. Environment variables -> `API_GROQ` or `GROQ_API_KEY`

Template file:
- `.env.example`

## Build and test

```powershell
.\gradlew.bat :app:assembleDebug
.\gradlew.bat :app:testDebugUnitTest
```

## Verify libraries are installed

```powershell
.\gradlew.bat :app:dependencyInsight --configuration debugRuntimeClasspath --dependency com.squareup.okhttp3:okhttp
.\gradlew.bat :app:dependencyInsight --configuration debugRuntimeClasspath --dependency com.google.android.material:material
```

## Prompt contract (strict JSON)

System prompt sent to model:

`Analyze the sentiment of this text and return only a JSON object with two keys: sentiment (values: happy, sad, or neutral) and score (a float from 0 to 1). Do not include markdown formatting or extra text.`

Expected response content:

```json
{"sentiment":"happy","score":0.91}
```

## Troubleshooting
- If you see missing key error: make sure `API_GROQ` is set and not placeholder.
- If request fails: verify internet connection and Groq API key/quota.
- If parsing fails: app shows exact error message in result area.
