# Sarvam Voice Agent

A responsive static landing page for the Sarvam Conversational AI voice widget, deployed with GitHub Pages. No build step or package manager is required.

## Use the site

1. Open the published Pages URL.
2. Enter your Sarvam API key and a user ID.
3. Select **Set up voice agent**, then **Begin call**.

The API key is not stored in this repository or in browser storage. It is passed to the widget in the current page and sent from your browser to Sarvam. Because anything entered into a public webpage is accessible to that browser session, use a restricted/short-lived key if available and do not enter it on a shared device. The app, organization, and workspace IDs are configured in `index.html`.

## GitHub Pages deployment

The workflow at `.github/workflows/pages.yml` publishes the repository root whenever a commit is pushed to `main`. In **Settings → Pages**, select **GitHub Actions** as the build and deployment source if GitHub Pages is not already enabled. The site URL will be shown there after the workflow succeeds.

## Configuration

Edit `index.html` to change the widget IDs, button label, colors, or page styling. The widget is loaded from `https://unpkg.com/sarvam-convai-embed`.
