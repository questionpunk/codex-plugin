# QuestionPunk for Codex

Plan usability tasks from your diff, test public previews, create surveys and analyze responses from Codex. This repository contains the public QuestionPunk plugin and a Codex marketplace catalog.

## Install

With a current Codex CLI:

```sh
codex plugin marketplace add questionpunk/codex-plugin --ref main
codex plugin add questionpunk@questionpunk
```

Start a new Codex chat after installing. You can use the plugin before you have a QuestionPunk account: ask Codex for a survey, and it writes the draft and gives you a link that opens it in QuestionPunk, where you can edit it and save it to an account. That link comes from the plugin's one server, `questionpunk-start` (**https://mcp.questionpunk.com/start**), which needs no sign-in and saves and reads nothing.

## Connect your account

To save drafts to your account, edit and publish studies and read results, add QuestionPunk's hosted server and sign in:

```sh
codex mcp add questionpunk --url https://app.questionpunk.com/api/v1
codex mcp login questionpunk
```

Sign in with your own QuestionPunk account in the browser and review the requested permissions, then start a new chat. Never paste an access token or password into a chat.

The account server is added this way rather than bundled in the plugin. In Codex CLI 0.169 the bundled server lost access to account, survey and template tools. Adding it with `codex mcp add` exposed the full catalog. Versions 1.1.0 to 1.1.3 of this plugin bundled it as `questionpunk-cloud`; after upgrading you can sign out of that one with `codex mcp logout questionpunk-cloud`.

This package contains no credentials, account identifiers, executable hooks, or local server processes. Each user connects their own account; installing the files alone does not authenticate a connection.

## Try it

- “Read this diff and propose three usability tasks. Show me success criteria. Do not run them yet.”
- “Compare this public preview to the last run. Use the same tasks and AI personas. Keep it unpublished.” AI walkthroughs use QuestionPunk credits. Use test data and a public URL that works without sign-in.
- "Make a short survey for the parents at our daycare about the new pickup schedule." (works before you sign in)
- "Create an unpublished draft called Onboarding feedback with three neutral questions."
- "Review my draft for unclear wording and confusing branching."
- "Summarize my study results with sample sizes and supporting evidence."
- "Set up a potluck sign-up for Friendsgiving with mains, sides and desserts."
- "Make a 10-question trivia quiz about the solar system for my class."
- "Set up voice interviews with customers who cancelled last month."

The plugin includes nine skills: `create-study`, `manage-study`, `review-study` and `analyze-results`; `ai-interview` (an AI interviewer by text or voice); `group-forms` (potluck, RSVP, sign-up sheet, find-a-time poll); `create-quiz` (scored and friend quizzes); `import-survey` (an existing questionnaire or form link, wording kept) and `test-build` (website usability tests). It discovers the current tools and uses saved study IDs and versions rather than assuming a tool prefix or inventing schemas. Draft creation does not authorize publication, sending invitations, purchasing recruitment, or generating respondent answers.

## Permissions and support

Research authoring requires `read` and `write`. Response and report tools require `responses:read`; if your connection does not expose those tools, reconnect through the host with the appropriate response permission or use QuestionPunk's report view. Only research your connected account can access is available. Existing QuestionPunk plan limits apply.

Disconnect in QuestionPunk **Settings → Integrations → Connected apps**. Disconnection stops future access; it does not erase content already returned to the assistant. See the [setup and support guide](https://mcp.questionpunk.com/docs) and [privacy policy and terms](https://www.questionpunk.com/legal).

## Distribution status

This repository is a direct installation source. OpenAI's public directory is shared by ChatGPT and Codex and requires a separate review and publication step. A repository release does not imply directory approval. Check the directory for the current listing rather than assuming it exists.

For local testing, replace the marketplace source in the install command with the absolute path to this repository. Marketplace paths resolve from the repository root.

## Package checks

```sh
npm run format
npm run lint
npm run build
```

The checks require Node.js and validate paths, the credential-free sign-in-free server, all nine skills, and public release metadata. Formatting uses a pinned Prettier version. No install scripts or runtime dependencies are included.

See [RELEASE.md](RELEASE.md) for source provenance and verified release evidence. The plugin is MIT licensed (see [LICENSE](LICENSE)). Report security issues as described in [SECURITY.md](SECURITY.md).
