# fireflies-to-google-docs-sync
A Make.com automation blueprint that fetches recent meeting transcripts from Fireflies.ai, processes the text using an iterator/aggregator loop, and saves them automatically as Google Docs.
# Automatically Save Fireflies.ai Transcripts to Google Docs

This repository houses the Make.com (formerly Integromat) scenario blueprint used to automatically fetch your AI-generated meeting transcripts from Fireflies.ai, process/format the text data, and back them up as individual documents within Google Docs.

## 🚀 How It Works
1. **Trigger (Fireflies.ai - List Transcripts):** Periodically checks your Fireflies account for newly processed meetings and retrieves the transcript payloads.
2. **Loop (Iterator):** Splits the array of transcript data chunks or conversational blocks into individual pieces.
3. **Compilation (Tools - Text Aggregator):** Merges the text blocks back together, ensuring clean formatting, paragraph breaks, or custom speaker layouts.
4. **Output (Google Docs - Create a Document):** Creates a dedicated document in your target Google Drive folder containing the final consolidated transcript.

## 📦 What's Included
* `/blueprints/fireflies-to-google-docs-sync.json`: The exported Make.com blueprint file.

## 🔧 Setup Instructions
1. Log into your **Make.com** dashboard.
2. Create a new scenario, click the three dots (`...`) on the bottom settings bar, and choose **Import Blueprint**.
3. Upload the `.json` blueprint configuration file from this repository.
4. Set up your app connections:
   * **Fireflies.ai Module:** Grant access using your Fireflies API Key / Personal Access Token.
   * **Google Docs Module:** Authenticate your Google account and specify the destination Google Drive folder where you want transcripts saved.
5. Save your progress and switch the scheduling toggle to **ON**.
