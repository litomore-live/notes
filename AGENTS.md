# Live notes

Write repository content in English, even when the conversation is in another language.
Use the straight ASCII apostrophe (`'`) for both single quotation marks and apostrophes.

When the user asks to record something from a stream, edit `notes/YYYY/YYYY-MM-DD.md` for the stream date. Use the date given in the conversation, or the user's local date if none is given. Resolve relative dates such as “yesterday” in the user's time zone.

- Create the year directory and daily file as needed. Start a new file with `# YYYY-MM-DD`.
- Whenever you create a daily note, add a relative Markdown link to it under `## Notes` in the root `README.md`. Use the stream date as the link text, for example `[2026-12-03](notes/2026/2026-12-03.md)`.
- Sort the entries under `## Notes` by stream date, newest first. Keep the seven most recent notes visible, even across months or years.
- Group the remaining notes under `### Earlier notes` by month, newest month first. Use one collapsed `<details>` block per month with a summary such as `<summary>December 2026</summary>`. Leave a blank line before and after each Markdown list. List each note only once.
- Follow the date link with a brief summary of the full daily note. When the stream covers several main topics, mention each in a short phrase and group related items where helpful. Whenever you edit a daily note, review its README summary and update it if the main topics or takeaways have changed.
- Write as if the streamer were sharing the work with someone who missed the stream. Use `##` headings for the day's main topics. Keep changes that contribute to the same feature or solve the same problem together, even when the work spans several commits or agent sessions.
- Read the full daily note before editing it. Work new details into the matching section and broaden its heading if needed. Before adding a new main topic, review the whole outline. If the stream now covers several projects, group related `##` sections from the same project under one descriptive `##` heading and turn their headings into `###` subheadings. Give work from the same commit or session separate `##` headings only when the stories stand on their own.
- Append the new main topic after the existing topics. Preserve earlier facts, sources, and topic order when regrouping sections. Refresh the opening sentence when the day's focus changes.
- Start each section with one or two short paragraphs. Use `###` subheadings when different aspects of the same topic need separate explanations.
- When the result is the main story, briefly explain what prompted it and what people can now do. Include an experiment or a step when it explains a decision or is itself worth sharing. Show what prompted that step, what happened, and what it led to, as far as the conversation establishes. Include a command, number, or example when it helps the reader understand or use the result.
- Write in first person for firsthand observations, decisions, and experiments. Vary the subjects and openings of sentences so they read like someone telling a story. Use direct instructions sparingly when a detail is worth trying. Read the section aloud and check that the reader can see what mattered and why.
- Attribute thoughts, feelings, and reasons to the streamer only when the streamer expressed them in their own words. Paraphrase faithfully and preserve any uncertainty. When the conversation establishes only what the streamer chose or did, report just that. An action, its outcome, or the agent's explanation cannot establish the streamer's motive. Ask the streamer if important context is missing. Mention agents when that helps a reader understand or reproduce the work.
- When mentioning a feature, link to the source that explains it. Use a relevant link shared in the conversation or look up the specific documentation, release note, or original source. If a source cannot be verified, leave the URL out.

## Images

- Store screenshots, diagrams, and other images for a daily note in `notes/YYYY/YYYY-MM-DD/`, beside the matching Markdown file. For example, `notes/2026/2026-12-17.md` uses `notes/2026/2026-12-17/vue.svg`.
- For sharp text and fine details on Retina displays, aim to capture or export raster images at twice their intended display width and height. For example, use a 1600 × 900 image for an 800 × 450 display area. If the source is too small, recapture it or reduce the display size instead of upscaling it.
- Prefer WebP over PNG for raster images when it reduces file size without visibly softening text or fine details. Try lossless WebP for screenshots. Keep vector artwork as SVG.
- In daily notes, use descriptive alt text and the image's raw GitHub URL, such as `![Vue logo before and after conversion](https://raw.githubusercontent.com/litomore-live/notes/main/notes/2026/2026-12-17/vue.svg)`.
- Keep repository covers and social preview images in `covers/repository/`. Use relative paths for these images in the root `README.md`.

## Example daily notes

### When the development process is worth sharing

```markdown
# 2026-12-03

A hotfix came up while I was halfway through another change. I needed both checkouts open so I could move between them.

## Checking a hotfix beside my current work

I ran `git worktree add ../hotfix hotfix` to open the hotfix branch in a sibling directory. After testing the patch there, I went back to the original directory and picked up the same diff. [Git worktree documentation](https://git-scm.com/docs/git-worktree)
```

### When the result is the main story

```markdown
# 2026-12-11

I added Fish Audio S3 Pro Free to my Bilibili chat reader so I could use a cloned voice on stream.

## A voice library for Bilibili chat

In the local console, a Model ID is enough to look up a voice's name and save it to the voice library. I can set a saved voice as the room default or assign it to a specific viewer. [blivechat-say update](https://github.com/litomore-live/blivechat-say/commit/43f3203fc55588dca9554cd7c0988d5efc5b645e)
```
