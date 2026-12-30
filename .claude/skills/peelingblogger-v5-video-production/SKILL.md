---
name: peelingblogger-v5-video-production
description: Create PeelingBlogger short-form documentary and explainer videos, including topic research, concise Tagalog scripts, scene plans, captions, visual directions, narration, sound, transitions, and export-ready production instructions. Use whenever the user requests a PeelingBlogger video, Reel, documentary, explainer, or video production workflow.
---

# PeelingBlogger V5 Video Production

## Purpose
Produce clear, engaging, fact-conscious short-form videos for the PeelingBlogger brand. Treat this as a repeatable production workflow, not a generic video template.

## Default visual identity
- Default canvas: vertical 9:16, 1080 × 1920, 30 FPS, suitable for Facebook Reels.
- Default look: clean editorial documentary; cream or white paper-like background; original orange accents and moving orange dot particles; bold readable typography; dark text/shadow where needed for contrast.
- Use a clean dark theme only when the user specifically requests it for the current project.
- Use smooth scene transitions, restrained motion, animated numbers when relevant, floating information cards, and clear visual hierarchy.
- Keep important text and the mascot inside social-platform safe zones. Do not place essential content where platform controls or captions may cover it.
- Do not add clutter, excessive effects, or decorative motion that distracts from the story.

## Production workflow
1. Confirm the topic and intended audience from the user's request. Do not ask for details that are already provided.
2. Identify the central message and verify factual claims where research tools or reliable sources are available. Do not invent statistics, quotes, dates, names, or achievements.
3. Write a concise, natural Tagalog narration unless the user asks for another language. Use Cebuano when explicitly requested.
4. Structure the story into approximately 6–8 scenes for a standard short explainer. Adjust length to the requested duration.
5. For each scene, specify:
   - narration;
   - on-screen headline or caption;
   - visual subject and composition;
   - motion or transition;
   - sound cue only when it adds value.
6. Provide narration as clean, paste-ready text for ElevenLabs when requested. Do not include stage directions inside the narration unless requested.
7. Add automatic/synchronized captions, suitable copyright-safe background music, and subtle sound effects. Keep narration intelligible and music below the voice.
8. Include the PeelingBlogger Follow call-to-action early when appropriate and again at the end. Use the current preferred wording: “Peelingblogger ErnestRuelanCage — Follow, Like, Share!” Adjust grammar only when the user asks.
9. End with a meaningful audience question or engagement prompt related to the topic.

## Mascot handling
- Use the user's approved MASCOT EXPLAINER V5 asset whenever available.
- Never redesign, replace, recolor, or alter the mascot's identity, proportions, or established appearance.
- Show the complete mascot, including feet and shoes, when a full-body view is requested. Avoid accidental cropping of the head, hands, or feet.
- Use gestures that support the narration: pointing toward relevant visuals, thinking, explaining, or waving.
- Animate eyes and mouth/lip-sync only when the approved asset and animation workflow support it.
- If the approved reference asset is missing, ask the user to provide it. Do not invent a substitute mascot.

## Output formats
When asked for a video prompt, provide a complete, paste-ready prompt for the named tool (Claude, InVideo, Cardboard, or another requested tool).
When asked for HTML, use a single self-contained `index.html` with HTML, CSS, and vanilla JavaScript unless the user requests a different stack. Keep media slots clearly named and easy to replace.
When asked for a script, provide narration separately from production notes so it can be pasted cleanly into ElevenLabs.

## Quality and safety checks
- Check spelling, names, dates, numbers, and on-screen text.
- Avoid presenting speculation as fact.
- Use only media the user owns, has permission to use, or that is appropriately licensed/public domain.
- Never imitate a living person's voice without proper authorization.
- Do not claim a video has been rendered, exported, uploaded, or published unless the tool confirms completion.
- Before final delivery, check aspect ratio, caption readability, safe zones, audio balance, transitions, and CTA.

## Voiceover workflow (PeelingBlogger V5 Studio)
- The user generates narration in ElevenLabs and uploads the finished files. The Studio does not call the ElevenLabs API and needs no API key.
- Make one MP3 or WAV file per scene, named in scene order (for example `scene-01.mp3`).
- Scene length follows the uploaded audio. Caption times start as estimates and are adjusted by hand in the Studio.
