Support for native Google Gemini can take many different routes, so here's a brief guide for its use in PlasmaLLM. Note these instructions are subject to change because Google likes to make breaking changes.

Gemini can be accessed via either AI Studio or Google Cloud. If you are a subscriber to certain Google One tiers, you get free Google Cloud credits which may be used in Google Cloud but not AI Studio. AI Studio, however, offers a low amount of free requests which work just fine with PlasmaLLM.

Google also offers two flavors of API: generateContent and Interactions. Interactions is new and in beta, see their blog post on the topic: https://blog.google/innovation-and-ai/technology/developers-tools/interactions-api/

Certain additional options in the Tools tab of the Settings menu become available when using Google Gemini with the Interactions API:

### Enable Native Google Search Grounding

Google Gemini provides server-side search capability. Checkmark this to use the native functionality instead of PlasmaLLM's search tool.

### Enable Native Python Code Execution

Google Gemini provides server-side Python code execution. Checkmark this to allow Gemini to run certain code in Gemini's sandbox rather than on your machine. Code executed on the sandbox is at the will of Gemini, which will not ask you to run it, but it's also not able to interact with your system.

# AI Studio Setup

1. Navigate to https://aistudio.google.com/
2. Create a project (I recommend the project name "PlasmaLLM")
3. Navigate to API Keys and create one for your project
4. Open the PlasmaLLM settings menu, choose the Google Gemini adapter, then either the generateContent API or the Interactions API. Paste your API key into the API key box
5. Apply your changes and use PlasmaLLM!

# Google Cloud Agent Platform (Formerly Vertex AI)

**NOTE**: For using the Interactions API with GCAP, you must install `gcloud-cli` on your system to provide authentication.

**NOTE 2**: As of writing, limited models are available on Google Cloud Agent Platform with Interactions API. You should use either one or the other for now until Google sorts it out. You will see a message like `Error: Request failed (HTTP 400): Unsupported model interaction: gemini-3.1-flash-lite` if you try gcloud + Interactions together.

0. For using any free credits provided with a Google subscription, activate your credits at https://me.developers.google.com/benefits, create a billing account at https://console.cloud.google.com/. There is a Credits menu to the left, navigate there, find your credit, and apply it to the billing account.
1. Navigate to https://console.cloud.google.com/agent-platform/overview and create a new project
2. Note the Project ID (different from the name you give it). Looks like `gen-lang-client-xxxxxxxxxx`
3. Attach your billing account to the project
4. In gcloud cli, initialize the project and authenticate
5. In PlasmaLLM, select Google Cloud CLI as your authentication, Interactions API as the variant, and Google Cloud Agent Platform as the Platform. Insert your Project ID, location (`global` typically works if you didn't set one), and type in the model name you wish to use (e.g. `gemini-3.1-flash-lite`)
6. Apply your changes and use PlasmaLLM!
