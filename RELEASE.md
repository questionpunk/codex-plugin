# Release 1.3.6

Built December 31, 2026 with `questionpunk-mcp/platforms/build-packages.mjs --version 1.3.6` from the QuestionPunk repository. Same servers as 1.3.0.

- Import a survey from a public Jotform link, with its show and hide rules. The builder lists what it had to leave out.
- See which question people quit at, and whether phones or a traffic source finish less often, when analyzing results.
- Review a survey that lives in Jotform.

# Release 1.3.5

Built December 30, 2026 with `questionpunk-mcp/platforms/build-packages.mjs --version 1.3.5` from the QuestionPunk repository. Same servers as 1.3.0.

- Change where an answer leads in one step, on a draft or a published study: all the branches of a question or section are checked and saved together, or nothing is.
- Set up the branching of an imported survey the same way.
- Read your scorecards, and answers coded in Coding Studio, when analyzing results.

# Release 1.3.4

Built December 30, 2026 with `questionpunk-mcp/platforms/build-packages.mjs --version 1.3.4` from the QuestionPunk repository. Same servers as 1.3.0.

- Change who sees a question on a published study, also after people have answered it. The first call says what the new logic does and saves nothing.
- Close or archive a study, and set its closing date, response limit, link and quotas.
- Save a version of a study, compare two versions and go back to one.

# Release 1.3.3

Built December 30, 2026 with `questionpunk-mcp/platforms/build-packages.mjs --version 1.3.3` from the QuestionPunk repository. Same servers as 1.3.0.

- A published study is edited in place and keeps its link. The skills say so, so an assistant doesn't rebuild a live survey to change a question.
- Exports can be a Stata file as well as Excel, CSV or SPSS.
- Imported branching uses skip logic to jump to a question or section, and display logic to show or hide one question.
- A new language can start as an untranslated copy of the main one.

# Release 1.3.0

Built December 12, 2026 with `questionpunk-mcp/platforms/build-packages.mjs --version 1.3.0` from the QuestionPunk repository. The plugin still bundles only the guest draft server. Connect your QuestionPunk account separately.

- Plan website tests from a change, run AI walkthroughs on a public preview on request and compare the exact runs by ID. AI walkthroughs consume credits. Tests for real participants publish a link on request.
- Set voice interview durations in milliseconds, verify the saved settings and report the returned cost estimate.
- Open study export links in a signed-in browser.

# Release 1.2.0

Built on November 13, 2026 with `questionpunk-mcp/platforms/build-packages.mjs --version 1.2.0 --skills ai-interview,analyze-results,create-quiz,create-study,group-forms,import-survey,manage-study,review-study` from the QuestionPunk repository's feature branch (PR in that repository). Same servers as 1.1.4.

New skills:

- `group-forms`: a potluck menu, RSVP, sign-up sheet or find-a-time poll from QuestionPunk's templates, which keep each item's claim limit and the shared list; without an account, the public template page.
- `create-quiz`: a scored quiz with an answer key, or a "how well do you know me" quiz that asks for the creator's own answers.
- `ai-interview`: an AI interview by text or voice, with its goal, greeting and topics to avoid.
- `import-survey`: an existing questionnaire, pasted or as a public Google Forms, Typeform, Microsoft Forms, SurveyMonkey or Qualtrics link, with its wording kept.

Every skill's sign-in steps now give only the Codex commands (`codex mcp add questionpunk --url https://app.questionpunk.com/api/v1`, then `codex mcp login questionpunk`).

Tested in Codex CLI 0.169.0, installed from this branch into an empty `CODEX_HOME` with ChatGPT apps off and no QuestionPunk sign-in: "Make a 6-question multiple-choice trivia quiz about the solar system for my 6th graders." Codex used `create-quiz`, called `survey_draft_link` once and gave the link, saying the answer key is set in the editor. Opening the link built the 6 questions and options as written, each with an empty answer key. Its sign-in advice still said "plugin settings". The skills now carry only Codex's connect steps (the build fills them per host); rerun with "Make a short survey for the parents at our daycare about the new pickup schedule", Codex called `survey_draft_link` and told the user to run `codex mcp add questionpunk --url https://app.questionpunk.com/api/v1`, then `codex mcp login questionpunk`.

# Release 1.1.4

Built on November 13, 2026 with QuestionPunk's package generator (`questionpunk-mcp/platforms/build-packages.mjs --version 1.1.4 --skills analyze-results,create-study,manage-study,review-study`) from the skills on production main revision `d39c6b15a4`. The four skills are byte for byte those of the Claude plugin 1.1.4 (questionpunk/claude-plugin): sign-in steps when QuestionPunk isn't connected, complete first drafts, and a draft link before sign-in.

Changes from 1.1.0:

- The plugin declares `questionpunk-start` (https://mcp.questionpunk.com/start), a server that needs no sign-in. Its one tool, `survey_draft_link`, turns a survey Codex wrote into a link that opens it in QuestionPunk as a guest draft. It saves and reads nothing.
- The OAuth server `questionpunk-cloud` is no longer bundled. In Codex CLI 0.169.0 a plugin's servers showed the model only their first 35 tools by name: the bundled server lost `user_get`, every `survey_*` tool and every `template_*` tool, and once the account was signed in the sign-in-free tool was cut as well. The same endpoint added with `codex mcp add` showed all 70 tools. The README gives that command, and the marketplace entry's authentication policy is now `ON_USE`, since the bundled server needs no sign-in.

Tested in Codex CLI 0.169.0 on macOS, installed from this branch with `codex plugin marketplace add` and `codex plugin add` into an empty `CODEX_HOME`, with ChatGPT apps turned off (`--disable apps`) so no other QuestionPunk connection applied:

- Not signed in (MCP sign-in kept in an empty file store): "Make a short survey for the parents at our daycare about the new pickup schedule." Codex used the `create-study` skill, called `survey_draft_link` once and gave the link. Opening the link built the draft in QuestionPunk with the same five questions, options and required flags. Its sign-in advice named ChatGPT's Plugins menu rather than the Codex command; the skills' sign-in steps will name Codex in the next release.
- Signed in (the endpoint added as a configured server, signed in through OAuth): a read-only request ("which account am I signed in as, and how many drafts do I have") called `user_get` and `survey_list` and changed nothing.

Formatting and package validation pass. The OpenAI directory listing is shared by ChatGPT and Codex and is updated separately; this repository does not change it.

# Release 1.1.0

Prepared on October 3, 2026 from latest QuestionPunk staging revision `0d896dd4952d7ec29970340b5b3820bf81da9587`. The four bundled skills are unchanged between that revision and production main revision `dfeb11027451a7c580381509fbd3f83bf123ee6c`. The existing live OAuth MCP endpoint is used; no backend deployment is required for this distribution package.

The format follows the current [OpenAI plugin packaging documentation](https://developers.openai.com/plugins/build/plugins): root portable `plugin.json`, `mcp.json`, `skills/`, OpenAI presentation metadata, and a repository marketplace. The logo comes from QuestionPunk's existing public Claude plugin.

Formatting and package validation passed. Codex CLI 0.160.0 installed and enabled version 1.1.0 and loaded all four skills. An isolated runtime loaded the bundled remote server and reached the live OAuth challenge requesting `read write responses:read`; this is connection discovery evidence, not an authenticated authoring test. Independent review identified a collision with an existing manually configured `questionpunk` server; the bundled connection is now named `questionpunk-cloud`.

The OpenAI portal currently shows QuestionPunk version 1.1.0 in review and not published. That is the shared ChatGPT/Codex submission; this repository does not replace or duplicate it.
