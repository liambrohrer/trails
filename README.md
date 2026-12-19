# Trailward

Trailward creates personalized hiking destination recommendations with the OpenAI Responses API. You can enter any place name in your hiking history; the AI interprets those names and chooses up to ten recommendations from the built-in US destination catalog.

## Requirements

- macOS, Windows, or Linux
- Node.js 18.17 or newer (the current Node.js LTS release is recommended)
- An OpenAI API key with API billing enabled

ChatGPT subscriptions and OpenAI API usage are billed separately.

## Set up on macOS

1. Install Node.js using the **LTS macOS Installer (.pkg)** from [nodejs.org](https://nodejs.org/en/download/). This installs both Node.js and npm.
2. Quit and reopen Terminal so it picks up the new commands.
3. Check that both commands are available:

   ```sh
   node -v
   npm -v
   ```

   If Terminal says `command not found`, Node.js is not installed or Terminal needs to be reopened.

4. In Terminal, go to the project folder and create your local settings file:

   ```sh
   cd /Users/liamrohrer/Documents/Education/Personal_Projects/trails
   cp .env.example .env
   open -e .env
   ```

5. In the `.env` file, replace `your_api_key_here` with your API key, save, and close it. Create a key from the [OpenAI API keys page](https://platform.openai.com/api-keys). The key is shown only when created, so save it securely.
6. Start the app:

   ```sh
   npm start
   ```

7. Keep that Terminal window open while using the app. Open or refresh <http://localhost:3000> in your browser.

## Run on another operating system

Copy `.env.example` to `.env` in the project folder, add your OpenAI API key, then run:

```sh
npm start
```

Open <http://localhost:3000> and keep the server process running while using the app.

## Troubleshooting

- **`npm: command not found`:** Install Node.js LTS from [nodejs.org](https://nodejs.org/en/download/), then quit and reopen Terminal. The app cannot start until `npm` is available.
- **“This site can’t be reached” at `localhost:3000`:** Start the server with `npm start` from the project folder. Leave that Terminal window open.
- **“Load failed” after clicking Find:** The page uses this message for any failed recommendation request. Check the Terminal window where `npm start` is running for an `OpenAI API error` line. A `401` usually means the key was rejected; confirm the `.env` value, save it, stop the server with Control+C, and start it again. A `429` can indicate an API usage limit or billing issue. Do not paste or share your API key when asking for help.
- **Changed `.env`:** Restart the server after editing `.env`; the key is read when the server starts.

## Privacy and location filtering

The API key stays on the server in `.env`. It is not included in browser code and `.env` is ignored by Git. Place names entered as hiking history are sent to the OpenAI API when you request recommendations. Recommendations are limited to US destinations in the built-in catalog. The nearby distance filter needs a catalog location selected from suggestions so the app can calculate distances from its stored coordinates.

The server uses `gpt-4.1-mini` by default. Set `OPENAI_MODEL` in `.env` to use a different Responses API model available to your account.
