---
name: edit_supplied_video
description: Edit a clip or screen recording the user supplied into a clean promo, keeping the source footage and voice they chose and hiding private material. Use when the user uploads a video and asks for an edit, a promo on the same clip, or private items hidden.
---

# Edit a Supplied Video

## Settle the source footage and the voice first

- Treat an edit of a supplied clip and a rebuild with new scenes as two different jobs. When the request could mean either, ask one short question before building anything.

- Ask the same way about the voice when it is not explicit, in the same short question as the footage choice. Keeping the user's own voice and recording a new voiceover are different jobs, and approving a plan does not settle either choice unless the plan stated it plainly and separately.

- Read wording such as edit this clip or make a promo on the same clip as an edit of the original footage. Trim or speed up silence and waiting, and add a frame, cover, or overlays around that footage.

- Rebuild scenes or record a new voiceover only when the user explicitly asks for that. Do not choose a rebuild because it hides private material more easily.

- State the footage source and the voice source as their own lines in any plan you show for approval, so the user can catch a wrong assumption before work starts.

- Check the user's standing creative rules in memory before designing, and follow them for music, imagery, cover frames, watermarks, and delivery format.

## Inventory private material before editing

- Watch the whole clip and sample frames throughout it before editing. List every private item with the time range where it is visible.

- Look beyond the item the user named. Check appointments and dates, chat and group names, profile photos, avatars, notifications, phone numbers, account names, and message previews.

- Check the easy places to miss. Headers and chat lists at the start, voice message thumbnails, scrolling lists, app switch moments, and the frames just before another app opens all leak.

- Separate the subject the user wants shown from private material around it. When a visible item could be either, ask before keeping or hiding it.

- Hide each private item for the full time it is visible, including transitions. Remap the hidden ranges after any trimming or speed change, since edited time no longer matches source time.

## Verify the finished edit frame by frame

- Extract still frames from the finished file with `muse.exec` and read them with `muse.read` before calling the edit ready. Sample the start, every scene change, the start and end of every hidden range, and every app switch.

- Confirm the audio in the finished file is the voice the user chose. Confirm the duration and that any requested cover frame opens the video.

- Fix any leak you find and check the corrected file again. Do not present a version as ready to publish until the frame check passes.

- When a leak is found after a version was already delivered, fix it without waiting to be asked, deliver the corrected version, and tell the user plainly not to publish the earlier one.

## Present the result

- Deliver the finished video, and the cover as a separate image when the user's rules or request call for it.

- Say in plain words whose voice is in the edit, what was hidden, and anything sensitive-looking that you deliberately kept, so the user can ask for it to be hidden too.

- Offer the copyable post text when the user usually publishes these videos, following their standing format for it.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

### When available

- These connectors depend on the user's channel or devices. `muse.connector_search` shows which ones this session has.

- [Descript](/opt/hatch/connectors/descript/CONNECTOR.md) for editing or exporting an existing video project.

## Alternatives for better results

- Build a contact sheet of sampled frames from the source clip when it is long. It makes the private material inventory faster and harder to miss.

- Speed up waiting and typing instead of cutting them when the user's voice runs over those moments. Cutting under speech breaks sentences.
