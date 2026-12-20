# Open AI Playground

A SvelteKit app exploring practical uses of the OpenAI API, focused on manufacturing and engineering workflows. Each tool sends structured prompts and validates the model's output against a Zod schema, so responses come back as typed data rather than free text.

## Features

### CAD Drawing Parser

- Upload an engineering drawing PDF (or load the included demo drawing)
- Extracts the drawing text with `pdf.js-extract`, then uses the OpenAI API to pull the **part number, description, and revision** from the title block
- Suggests manufacturing operations (e.g. milling, laser cutting, galvanizing) based on the materials and details on the drawing
- Displays the matching 3D STEP model in the browser with Three.js and `occt-import-js`, parsed in a web worker

![PDF Scanner](https://raw.githubusercontent.com/ubemacapuno/images-for-github-readme/main/pdf-scanner.webp)

### Bug Ticket Generator

- Turns a short issue summary into a structured ticket: title, description, acceptance criteria, steps to reproduce, technical notes, priority, and labels
- Tickets are saved to PocketBase and can be edited in place

![Ticket Generator](https://raw.githubusercontent.com/ubemacapuno/images-for-github-readme/main/ticket-generator.webp)

### Other tools

- **CSV to TypeScript:** generates TypeScript types from the structure of an uploaded CSV
- **Video summaries:** summarizes a YouTube video from its transcript

## Design notes

- **Schema-validated output:** every OpenAI response is parsed against a Zod schema (`zodResponseFormat`), so malformed responses fail instead of reaching the UI
- **Input limits:** requests are token-counted and rejected above 4,000 tokens
- **Authentication:** Google OAuth through PocketBase; tools require a signed-in user
- **Environment guards:** features that need a long-running server (like PDF parsing) are disabled in serverless production builds and run locally
- **Testing:** Playwright end-to-end tests

## Stack

- **Frontend:** [SvelteKit](https://kit.svelte.dev/), [Tailwind CSS](https://tailwindcss.com/), [shadcn-svelte](https://www.shadcn-svelte.com/), [Three.js](https://threejs.org/)
- **Backend:** SvelteKit server routes, [OpenAI API](https://openai.com/api/), [Zod](https://zod.dev/)
- **Database & auth:** [PocketBase](https://pocketbase.io/)

## Running locally

1. Clone the repository and install dependencies:

```sh
git clone https://github.com/ubemacapuno/open-ai-playground.git
cd open-ai-playground
pnpm install
```

2. Create a `.env` file in the root directory:

```
OPENAI_KEY=your_openai_api_key
PUBLIC_POCKETBASE_URL=your_pocketbase_server_url
VITE_ENVIRONMENT=dev
```

See the [OpenAI API documentation](https://help.openai.com/en/articles/9186755-managing-your-work-in-the-api-platform-with-projects) to create an API key, and the [PocketBase documentation](https://pocketbase.io/docs/) to set up the database. Google sign-in is configured as an OAuth2 provider in PocketBase.

3. Start the dev server:

```sh
pnpm run dev
```

Run the end-to-end tests with `pnpm run test:e2e`.
