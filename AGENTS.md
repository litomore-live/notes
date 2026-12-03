# Live notes

Write repository content in English, even when the conversation is in another language.

When the user asks to record something from a stream, edit `notes/YYYY/YYYY-MM-DD.md` for the stream date. Use the date given in the conversation, or the user's local date if none is given. Resolve relative dates such as “yesterday” in the user's time zone.

- Create the year directory and daily file as needed. Start a new file with `# YYYY-MM-DD`.
- Whenever you create a daily note, add a relative Markdown link to it under `## Notes` in the root `README.md`. Use the stream date as the link text, for example `[2026-12-03](notes/2026/2026-12-03.md)`.
- Follow the date link with a brief summary of the full daily note. When the stream covers several main topics, mention each in a short phrase and group related items where helpful. Whenever you edit a daily note, review its README summary and update it if the main topics or takeaways have changed.
- Give each topic a `##` heading. Read the day's existing note first. Append new bullets under the matching heading, or add a section at the end for a new topic. Preserve earlier entries and their order.
- Keep each bullet to one takeaway a viewer can use. Condense the conversation and retain exact names, commands, or flags when they matter.
- When mentioning a feature, link to the source that explains it. Use a relevant link shared in the conversation or look up the specific documentation, release note, or original source. If a source cannot be verified, leave the URL out.

## Example daily note

```markdown
# 2026-12-03

## Git worktrees

- Use `git worktree add ../hotfix hotfix` to check out the `hotfix` branch in a separate directory while keeping your current checkout open. [Git worktree documentation](https://git-scm.com/docs/git-worktree)
```
