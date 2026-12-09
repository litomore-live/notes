# Live notes

Write repository content in English, even when the conversation is in another language.
Use the straight ASCII apostrophe (`'`) for both single quotation marks and apostrophes.

When the user asks to record something from a stream, edit `notes/YYYY/YYYY-MM-DD.md` for the stream date. Use the date given in the conversation, or the user's local date if none is given. Resolve relative dates such as “yesterday” in the user's time zone.

- Create the year directory and daily file as needed. Start a new file with `# YYYY-MM-DD`.
- Whenever you create a daily note, add a relative Markdown link to it under `## Notes` in the root `README.md`. Use the stream date as the link text, for example `[2026-12-03](notes/2026/2026-12-03.md)`.
- Sort the entries under `## Notes` by stream date, newest first.
- Follow the date link with a brief summary of the full daily note. When the stream covers several main topics, mention each in a short phrase and group related items where helpful. Whenever you edit a daily note, review its README summary and update it if the main topics or takeaways have changed.
- Write each note as a short daily report in the streamer's voice. After the date, open with the question, decision, or outcome that best sums up the stream.
- Give viewers the context for each topic before introducing the solution or usage commands. Explain what the streamer was trying to do and what prompted the work. If that context is missing, ask the streamer before drafting the topic.
- Attribute thoughts, feelings, and reasons to the streamer only when the streamer expressed them in their own words. Paraphrase faithfully and preserve any uncertainty. When the conversation establishes only what the streamer chose or did, report just that. An action, its outcome, or the agent's explanation cannot establish the streamer's motive.
- Use "I" for the streamer's observations, decisions, and work. Treat agents as tools the streamer uses to do that work. Include a question, hypothesis, or exchange only when it explains a decision, resolves an uncertainty, or gives viewers something they can apply. Tell it from the streamer's point of view, and quote the wording when it matters. Mention agent use when it helps viewers understand the topic or reproduce the work.
- Give each main topic a descriptive `##` heading. In one or two short paragraphs, report what changed or what you learned, and explain what viewers can do with it. Keep exact names, commands, flags, or dimensions when they help a viewer use the result.
- Read the day's existing report before editing it. Work new details into the matching section, or add a section at the end for a new topic. Preserve earlier facts, sources, and topic order. Refresh the opening sentence when the day's focus changes.
- When mentioning a feature, link to the source that explains it. Use a relevant link shared in the conversation or look up the specific documentation, release note, or original source. If a source cannot be verified, leave the URL out.

## Example daily note

```markdown
# 2026-12-03

Today I tried a Git worktree so I could switch to a hotfix without putting away my current work.

## A separate checkout for the hotfix

I ran `git worktree add ../hotfix hotfix` to check out the existing `hotfix` branch in a sibling directory. That left my in-progress edits in the original checkout, ready to pick up after the fix. [Git worktree documentation](https://git-scm.com/docs/git-worktree)
```
