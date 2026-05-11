Support for native Google Gemini can take many different routes, so here's a brief guide for its use in PlasmaLLM. Note these instructions are subject to change because Google likes to make breaking changes.

Gemini can be accessed via either AI Studio or Google Cloud. If you are a subscriber to certain Google One tiers, you get free Google Cloud credits which may be used in Google Cloud but not AI Studio. AI Studio, however, offers a low amount of free requests which work just fine with PlasmaLLM.

# AI Studio Setup

1. Navigate to https://aistudio.google.com/
2. Create a project (I recommend the project name "PlasmaLLM"
3. Navigate to API Keys and create one for your project
4. Open the PlasmaLLM settings menu, choose the Google Gemini adapter, then the Interactions API. Paste your API key into the API key box
5. Apply your changes and use PlasmaLLM!

# Google Cloud Agent Platform (Formerly Vertex AI)

**NOTE**: For using the Interactions API, you must install `gcloud-cli` on your system to provide authentication. The old generateContent API will work with a key, but is being deprecated by Google on June 8, 2026.

0. For using any free credits provided with a Google subscription, create a billing account at https://console.cloud.google.com/. There is a Credits menu to the left, navigate there, find your credit, and apply it to the billing account.
1. Navigate to https://console.cloud.google.com/agent-platform/overview and create a new project
2. Note the Project ID (different from the name you give it). Looks like `gen-lang-client-xxxxxxxxxx`
3. Attach your billing account to the project
4. In gcloud cli, initialize the project and authenticate
5. In PlasmaLLM, select Google Cloud CLI as your authentication, Interactions API as the variant, and Google Cloud Agent Platform as the Platform. Insert your Project ID, location (`global` typically works if you didn't set one), and type in the model name you wish to use (e.g. `gemini-3.1-flash-lite`)
6. Apply your changes and use PlasmaLLM!
