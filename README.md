# Trailward

Trailward creates personalized US hiking destination recommendations with the OpenAI Responses API. Users can type any place name in their hiking history; the recommendation agent interprets those names and chooses from the built-in US destination catalog.

## Run locally

1. Install Node.js 18.17 or newer.
2. Copy `.env.example` to `.env` and add an OpenAI API key.
3. Run `npm start`.
4. Open <http://localhost:3000>.

The API key stays on the server and must not be added to browser code or committed. The AI request uses the `gpt-4.1-mini` model by default; set `OPENAI_MODEL` in `.env` to choose another Responses API model available to your account.

The optional nearby distance filter uses the catalog's coordinates. Select a place from the suggestions so distances are measured against a known point. Recommendations are restricted to the US destinations in the catalog.
