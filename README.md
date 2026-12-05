# Groq Inline Suggestions

A VS Code and VSCodium extension that uses the [Groq API](https://console.groq.com/) to suggest code. It supports Python, Django, JavaScript, React, TypeScript and HTML by default.

## Features

- **Ghost-text suggestions:** See code completions at the cursor as you type.
- **Next-edit suggestions:** Request a localized edit and review a diff before applying it.
- **Ruff integration:** Python linting, formatting, optional format on save, and safe auto-fix previews.
- **Snooze:** Pause automatic ghost-text suggestions for five minutes.
- **Configurable:** Choose a Groq model, completion delay, token limit and supported language IDs.
- **Local API usage:** View successful responses and reported token counts from this extension.
- **Sidebar dashboard:** Open controls from the bottom status bar to view usage, switch keys, snooze, and access Groq and Ruff actions.
- **Two API keys:** Select Key A or B and optionally retry with the other key. Both keys are stored using the editor's Secret Storage API.

> Next-edit suggestions are currently **on demand**, not automatic predictions. The snooze and main on/off switch control ghost text; next edits have a separate setting.

## Requirements

- VS Code or VSCodium version **1.85 or newer**.
- A Groq account and API key.
- An internet connection and access to a supported Groq model.
- Node.js and npm if you are building the VSIX from source.
- Windows x64: Ruff is bundled; no separate Ruff installation is needed. On other platforms, install [Ruff](https://docs.astral.sh/ruff/installation/) separately or configure its executable path. AI features do not require Ruff.

## Get a Groq API key

1. Go to [Groq Console](https://console.groq.com/) and sign in or create an account.
2. Open the [API Keys page](https://console.groq.com/keys).
3. Create an API key and copy it. Keep it private: do not commit it to GitHub or paste it into an issue.
4. After installing the extension, open the Command Palette and run **Groq Inline: Set API Key**. Choose Key A or B, then paste your key into the password input. Key A is selected by default.

Groq model availability, access, rate limits and pricing depend on your account. See the [Groq documentation](https://console.groq.com/docs/models) for available models.

## Install in VS Code or VSCodium

### From a VSIX file

1. Download `groq-inline-suggestions-1.9.2-win-x64.vsix` from this repository (or its Releases page, if available). Open the file on GitHub and use the download button.
2. Open **VS Code** or **VSCodium**.
3. Open the **Extensions** view.
4. Click the **…** menu at the top of the Extensions view and select **Install from VSIX…**
5. Select the downloaded VSIX file and reload the editor if prompted.
6. Run **Groq Inline: Set API Key** from the Command Palette, choose Key A, and enter your Groq API key.

Alternatively, install from a terminal, replacing the path with the actual location of your VSIX:

```bash
# VS Code
code --install-extension ./groq-inline-suggestions-1.9.2-win-x64.vsix

# VSCodium
codium --install-extension ./groq-inline-suggestions-1.9.2-win-x64.vsix
```

### Build a VSIX from source

If the extension source files are available (including `package.json`, `extension.js`, `media/` and `bin/`), open a terminal in the source folder and run:

```bash
npm run package
```

This uses `npx` to run `@vscode/vsce` and creates a VSIX file in the current folder. A repository containing only the VSIX cannot be built from source. Install it using the steps above. Packaging requires Node.js, npm and network access to download the packaging tool.

To try the source without packaging, open the source folder in VS Code or VSCodium and press **F5** to start an Extension Development Host. Run **Groq Inline: Set API Key** in the new window.

## Use

### Ghost-text suggestions

1. Make sure **Editor: Inline Suggest Enabled** is turned on in the editor settings.
2. Open a supported file, such as a Python or React file, and begin typing.
3. Pause briefly for a suggestion. Press **Tab** to accept it or **Escape** to dismiss it.

Click **Groq: On/Off** in the bottom status bar to open the sidebar dashboard for usage, ghost text, snooze, next edits, and API keys. Choose **More actions** for model and Ruff controls. You can also run **Groq Inline: Snooze for 5 Minutes** or **Groq Inline: Resume Suggestions** from the Command Palette.

### Next edit

Open a supported file and run **Groq Inline: Suggest Next Edit**. Review the displayed diff and choose **Apply** to make the change, or dismiss the prompt to leave the file unchanged. If the file changes while the suggestion is being generated or reviewed, the extension discards the suggestion.

Use **Groq Inline: Toggle Next Edit Suggestions** to enable or disable the feature separately from ghost text.

## Multiple Groq API keys

You can save two Groq keys in Secret Storage. Your existing key is retained as **Key A**.

1. Click **Groq** in the bottom status bar, choose **Set key**, and save Key A and/or Key B.
2. Use the **Active API key** dropdown to select Key A or Key B directly in the dashboard. Only the selected key is used by default.
3. Optionally enable **API key fallback** to enable retries with the other key. You can also set `"groqInline.keyFallback": true` in user settings.
4. Use **Groq Inline: Clear API Key** to remove either slot.

With fallback enabled, a request is retried once with the other saved key on authentication or permission errors (401/403), rate limits (429), server errors (5xx), or network errors. It does not permanently change your selected key; the next request starts with that key again. Model errors such as 404 do not trigger a retry. Fallback will not help if both keys share the same account or organization limits, and all retries remain subject to Groq's terms, rate limits and billing. A retry sends the same code context to the account associated with the other key. The local API usage counter is tracked separately for each key slot and may omit failed or cancelled requests.

## API usage

Click the Groq status-bar control and choose **Usage details**, or run **Groq Inline: Show API Usage**. The local counter records successful Groq responses and their reported input, output and total tokens for both ghost text and next edits, separately for key slots A and B. The selected slot is displayed; a successful fallback is counted against the key that actually handled it. Use **Reset counter** in the usage dialog or run **Groq Inline: Reset API Usage** to clear the currently selected slot. If you replace a key in a slot, reset that slot manually to start its count over.

Per-slot tracking begins with version 1.9.2 and covers only this extension installation. Earlier combined usage is preserved as unassigned history in Usage details because it cannot be reliably split by key. The per-key counts do not include earlier usage, other apps, account-wide totals or cost. Failed and cancelled requests may still count toward Groq billing even though they are not counted here. If Groq does not report token usage on a response, it is counted separately. For authoritative account usage, limits and billing, check Groq Console.

## Ruff: Python linting and formatting

1. On **Windows 64-bit (Intel/AMD)**, Ruff is included with the extension. Leave **Groq Inline: Ruff Path** empty to use the bundled executable. If you previously set a custom path, clear that setting.
2. Trust the workspace, then open a saved Python file. Ruff diagnostics appear in the editor and **Problems** panel as you type.
3. Run **Groq Inline: Format Python File with Ruff** from the Command Palette to format the current file. Run **Groq Inline: Check Python File with Ruff** to check it immediately.

The bundled executable is Ruff 0.17.6 for Windows x64, distributed under the MIT license (see `bin/RUFF-LICENSE`). Other operating systems and processor architectures require a separately installed Ruff executable on PATH or a custom executable configured in **Groq Inline: Ruff Path**.

Ruff reads its normal project configuration, such as `pyproject.toml` or `ruff.toml`. Linting uses the current unsaved document text; formatting modifies the editor buffer but does not save it. Set `groqInline.ruff.enabled` to `false` to disable automatic diagnostics. Formatting remains available separately. The extension runs Ruff only in trusted workspaces and only on saved, local Python files. If you already use the official Ruff extension, disable diagnostics in one extension to avoid duplicate warnings. Ruff auto-fixes are available through the preview command below; individual lightbulb quick fixes are not currently supported.

### Preview and apply Ruff auto-fixes

Open a saved local Python file in a trusted workspace and run **Groq Inline: Preview Ruff Auto-Fixes**. The command runs Ruff against the current editor contents and opens a diff. Select **Apply** to update the editor buffer, or dismiss the prompt to discard the changes. Save the file separately. If the document changes while Ruff runs or while you review the diff, fixes are discarded.

Only Ruff's safe fixes are enabled; not every diagnostic is automatically fixable. The command uses your project's Ruff configuration and does not need the Groq API or the Ruff diagnostics setting to be enabled. On Windows x64, Ruff is bundled; other platforms require a separate Ruff executable.

### Format Python on save

Enable **Groq Inline: Ruff Format On Save** in Settings, or add `"groqInline.ruff.formatOnSave": true` to `settings.json`. It is disabled by default. Ruff must be available (it is bundled on Windows x64) and the workspace trusted. Formatting runs before saving and only applies to saved local Python files; if Ruff fails or takes too long, the file is saved without formatting. If you already use another format-on-save extension, disable one formatter to avoid conflicting edits. This setting is independent of `groqInline.ruff.enabled`, which controls lint diagnostics.

## Settings

Search for **Groq Inline Suggestions** in the editor's Settings UI, or configure these in `settings.json`:

```json
{
  "groqInline.enabled": true,
  "groqInline.nextEditEnabled": true,
  "groqInline.keyFallback": false,
  "groqInline.model": "openai/gpt-oss-120b",
  "groqInline.delayMs": 600,
  "groqInline.ruff.enabled": true,
  "groqInline.ruff.formatOnSave": false,
  "groqInline.ruff.path": "",
  "groqInline.ruff.delayMs": 800,
  "groqInline.maxTokens": 256,
  "groqInline.languages": [
    "python",
    "javascript",
    "javascriptreact",
    "typescript",
    "typescriptreact",
    "html",
    "django-html"
  ]
}
```

The default model is `openai/gpt-oss-120b`. If it is unavailable to your account, set `groqInline.model` to another supported Groq model ID. For Django templates, add the language ID provided by your template extension if it differs from those listed above.

## Troubleshooting

- **No ghost text:** Check that **Groq: On** is shown, the editor's inline suggestions are enabled, your file's language ID is in `groqInline.languages`, and your API key is set. Start typing and pause; an empty file does not trigger a request. Other completion extensions may also affect what you see.
- **Model not found or access denied:** Verify `groqInline.model` against models available to your Groq account. The older `llama-3.3-70b-versatile` default has been retired; change any explicit setting that still uses it.
- **API error:** Check your key, network connection, model access and Groq account limits. Run **Groq Inline: Set API Key** to replace the key.
- **Ruff not found:** On Windows x64, clear `groqInline.ruff.path` to use the bundled executable. On other platforms, install Ruff and check `ruff --version`, or set the path to your executable. Trust the workspace and check that the file is a saved local Python file.
- **Next edit unavailable:** Check that `groqInline.nextEditEnabled` is true, a supported file is open and an API key is set.

## Privacy and security

For ghost text, the extension sends the file's basename and up to 12,000 characters before and 4,000 characters after the cursor to Groq. For a next edit, it sends the basename and up to 201 lines around the cursor, capped at approximately 18,000 characters. Requests go to `api.groq.com`. Review your organization's policies and Groq's terms before using the extension with confidential code.

Generated code can be incorrect or insecure. Review suggestions before accepting or applying them. To remove your key, run **Groq Inline: Clear API Key**.

## Publishing this repository

Do not commit API keys, `.env` files, or other secrets. You can commit the VSIX to the repository for users to download, or attach it to a GitHub Release. The repository itself does not automatically create a release.
