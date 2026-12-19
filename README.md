Cinematic Video Prompt Engineer
English edition · maintained by walid23dz





Turn a single plot line, a novel excerpt, or a script into a shooting prompt you can hand straight to a video model. Or do just one step of the job: break a story into scenes, design reference images, continue an existing clip, or find out where a finished video starts drifting from what you expected.
About this fork · See it in action · Quick start · Workflow · Duration rules · Installation · Examples · Changelog · Files & feedback · Credits · License
About this fork
This repository is a fork of CyberJ0605/cinematic-video-prompt-engineer-skill, published as the English edition.
What changed
Details
README
Fully translated into English and redesigned for easier scanning: cleaner navigation, consistent tables, and all four examples localized.
Examples
Every sample prompt and sample skill output has been translated into English. The Korean dialogue in Example 4 is kept in its original language, because it is the performance itself.
Skill package
cinematic-video-prompt-engineer/ is the upstream v2.0.0 skill, unmodified. Only the documentation page was localized.
Credit
The skill design, workflow, and rule library belong to the original author, CyberJ0605 (赛博杰尼). See Credits.
See it in action
Demo
What to watch for
A court lady goes from smiling to crying
Does the smile crack first, or do the tears fall first?
A woman living alone finds a stranger's key
The lock, the gaze, and the key — which one tips off the audience first?
Three people at the New Year's Eve dinner table
While the father speaks, how does the mother's silence change the daughter's judgment?
30-second urban marriage argument · dense Korean dialogue
In fast dialogue, where does she catch a breath, and where does the camera stay on the listener?
The full examples below keep the original inputs and outputs so you can compare them with the videos. They are samples from past sessions, not outputs regenerated for v2.0.0.
Quick start
After installing, select cinematic-video-prompt-engineer in an assistant that supports Skills, or send the plot below using whatever invocation syntax your assistant supports:
Use $cinematic-video-prompt-engineer in direct-video mode, 16:9, and write a 12-second scene.
The father sets two train tickets on the dinner table. The daughter glances at them, pushes one back, and says: "I'm going on my own this time."
The father doesn't pick it up. Keep the line verbatim. No music.
By default you'll get a brief story diagnosis and a cinematic rewrite strategy first, then the deliverable for the current stage. In this scene, the key beat is whether the father reaches for the ticket after the daughter pushes it back. The prompt might read:
Sample excerpt · 7–12s: The corner of the ticket scrapes across the table and stops beside the father's right hand. By the time the daughter finishes "on my own," her hand is already back under the table. The father's index finger lifts, then presses back down on the tabletop. The camera does not cut, leaving the gap between the ticket and the two hands in frame. The kettle hums softly in the kitchen. No one speaks again.
To change the deliverable, add one sentence:
You say
What you get this turn
"Give me the diagnosis and rewrite strategy first, wait for my confirmation."
Direction first, no finished prompt yet. Say "continue" once you approve.
"Just the final prompt."
Analysis skipped; keeps the chosen production path and assets.
"Only analyze why this prompt is too long. Don't rewrite it."
Points out repetition and conflicts; no finished video needed.
"Just a text prompt for a single three-panel storyboard image."
One text prompt for the storyboard image, with no asset pack or video script.
Workflow
v2.0 still installs as a single main Skill. The assistant reads the relevant rules for performance, cinematography, sound, movement, reference images, and repair based on the task at hand. The main package works standalone; this repo does not include the optional action-choreography sub-skill.
Path 1: Write the video directly
Best for creators with no reference images, or those who want to test a version of the story first. Each prompt spells out the characters, setting, opening action, and key props so it still reads clearly when pasted into a fresh session.
Performance & dialogue: decide why the character speaks before mapping gaze, breath, pauses, and reactions onto specific words. Keep the specified lines, language, speaker, and order. For dense dialogue, first judge whether it can be performed; don't cut words against a fixed character count.
Cinematography & blocking: choose shot size, movement, and cut points based on the evidence the audience needs to see. A locked-off camera doesn't mean frozen characters; a oner can move the camera, but never skips action with hidden cuts.
Sound & lighting: place sound effects at the exact moment the event happens, and establish the source, space, and lighting changes. For example, once the door closes, street noise turns muffled first rather than vanishing outright.
Action & outcome: hand-offs must show who grips firmly and who lets go; suspense must separate clues the audience has seen from clues the character has actually noticed.
Path 2: Reference images first
Best for projects that reuse characters, locations, or props across scenes, or that want to lock composition, light source, and color palette.
Inventory assets: reuse what already exists first. If you're only planning this scene, list only what this scene needs; if you ask for a full-film base image pack, cover every necessary scene.
Prepare base images: provide image prompts for solo character cards, empty sets, and key props as needed. For multi-character relationship sheets, action keyframes, or first/last frames, confirm the base images they depend on first.
Verify against real images: state which image governs identity, space, pose, or light and color. Treat the images actually selected as ground truth; don't treat planned-but-unrendered details as fact.
Write the video prompt: bind assets briefly and spend the word count on action, dialogue, camera movement, and change. The first frame usually only locks the opening; it doesn't restrict the shot size of the whole video.
9:16 vertical, a Song-dynasty couple facing each other across a table. The wife pushes the divorce paper across; the husband reaches out and stops. She stands and leaves.
Use the reference-first path. List the asset checklist only, note which assets can be reused, and wait for me to pick images before continuing.
If you already have a storyboard sheet, blocking previz, reference video, or audio, you can assign each a role — e.g. "use only the two characters' blocking from the video; don't inherit the characters, costumes, or voices." Continuous action in a storyboard doesn't have to become cuts, and panel lines and numbers don't need to make it into the final video.
Long stories & continuations
Task
Example request
How it's handled
Pick the highlight
"Just pick the one segment most worth shooting."
Choose an event or turn that stands on its own.
Full adaptation
"Cover the whole text; give me only an overall structure table for a continuous short film first."
Split into segments by cause and effect; list duration, characters, prop states, and connection points; wait for you to continue.
Next scene
"He tucks the letter into his left pocket and gets up to leave."
Inherit the previous segment's held objects, positions, and emotions; advance the story from a new angle.
Add an opening
"Add 5 seconds before this call showing her picking up the phone."
Work backward from the first frame of the existing clip; write the new action in normal chronological order.
Extend the ending
"Original clip is 12s; extend to 15s, keeping only rain and silence."
Write only the new 3 seconds; don't repeat dialogue or force new plot.
Review & repair
Provide the original request, the prompt actually submitted, and the final video with sound, and point out the moment you care about most. With screenshots only, you can evaluate composition, color, and visible states, but not judge full action or sound.
Review only: "Does she actually look at the brass key on the tray? Don't revise the draft yet."
Local edit: "Remove only the music from 3–6s of the original clip; keep dialogue, ambience, and picture." Returns an edit instruction limited to that time range and object.
Revise the generation prompt: "She cries too early. Change only the second shot; the first tear must fall after 'You should go.'"
Low-cost test: "Whenever A's voice-over starts, B keeps mouthing along. Give me the shortest validation plan first." Separate voice vs. lip-sync issues before deciding what to change.
Duration rules
Default: each clip is at most 30 seconds — and doesn't default to filling all 30 seconds. When no duration is specified, choose based on the actual action, lines, pauses, and reactions. When a longer single clip is explicitly requested, 45s, 60s, or longer is allowed.
Input
Output
60s total, written in segments
Multiple segments totaling 60s, each at most 30s by default
Single 45s clip, cuts allowed
One complete 0–45s timeline, may contain multiple shots
60s oner (one continuous shot)
One continuous timeline; no restart or cut at 30s
Max 45s per segment
Single segments may exceed 30s; not required to fill 45s
View the character budget for the final video prompt
This project primarily delivers text prompts that can be used with video models such as Seedance, Kling, MiniMax H3, Wan3.0, and Hailuo. Writing a 60-second prompt does not mean your target platform can generate a 60-second video in one go. Actual generation, asset input, editing capabilities, and cost depend on the tool you use; requesting text alone does not automatically submit a generation job.
Installation
Agent tool users
In Codex, Claude Code, WorkBuddy, or any agent tool that supports Skill installation, send:
Please install the skill from this link: https://github.com/walid23dz/cinematic-video-prompt-engineer-skill
Manual install
Download the repo ZIP and unzip it. Place the entire cinematic-video-prompt-engineer folder into your assistant's skills directory. When you open that folder you should see SKILL.md, references/, agents/, and scripts/ — don't copy only the entry file. Reopen your session and select the skill the way your assistant provides.
Updating an installed version
If you have v1.9.7 or newer installed, invoke the skill first, then send:
Update yourself
The assistant needs access to GitHub and write access to the current install directory. The update flow compares the official main package, backs up the files being replaced, and verifies the result. Start a new session after a successful update. If your older version doesn't have this entry point, reinstall.
Note for this fork: the skill's self-update compares against the official upstream package. If you want the upstream behavior, install from the original repository.
If your chat tool doesn't support Skill installation, try the universal prompt edition. That file is maintained separately and does not include the full v2.0 rule library or the self-update flow.
Examples
Expand each example to see the full prompt from that session. If a video won't play inline, click "View video file."
Example 1: Emotional close-up — a court lady goes from smiling to crying
What it tests: micro-expression progression, eye changes, and restrained tears in an extreme close-up long take.
Original plot
Keep the same ancient court lady throughout; use an extreme close-up long take to show her going from a forced smile to completely breaking down in tears.
How it was invoked
Use $cinematic-video-prompt-engineer to write an extreme close-up long-take emotional scene of an ancient court lady going from smiling to crying. Keep the character, costume, and candlelit palace background unchanged. No dialogue at all.
Generated video
<video src="./assets/demos/emotional-closeup.mp4" controls width="720"></video>
View video file
View the skill output
Example 2: Suspense — a woman living alone finds a stranger's key
What it tests: low-light suspense space, sound cues, and building fear without directly revealing the danger.
Original plot
Late at night, a woman living alone comes home and finds a key on the entryway shoe cabinet that isn't hers. She assumes she just forgot, walks into the living room, and hears a faint phone vibration from the bedroom.
How it was invoked
Use $cinematic-video-prompt-engineer to handle this plot:
Late at night, a woman living alone comes home and finds a key on the entryway shoe cabinet that isn't hers. She assumes she just forgot, walks into the living room, and hears a faint phone vibration from the bedroom.
Generated video
<video src="./assets/demos/suspense-key.mp4" controls width="720"></video>
View video file
View the skill output
Example 3: Multi-person dialogue — New Year's Eve dinner table conflict
What it tests: line timing in multi-person dialogue, reaction shots, family power dynamics, and the atmosphere of silence.
Original plot
At the New Year's Eve dinner table, a family of three is eating. The father suddenly announces he's going to sell the family's old house. The mother pretends to serve food and says nothing. The daughter stops her chopsticks and asks why. The father says it's for her own good. The daughter realizes her parents decided long ago, and the atmosphere turns cold.
How it was invoked
Use $cinematic-video-prompt-engineer to handle this plot:
At the New Year's Eve dinner table, a family of three is eating. The father suddenly announces he's going to sell the family's old house. The mother pretends to serve food and says nothing. The daughter stops her chopsticks and asks why. The father says it's for her own good. The daughter realizes her parents decided long ago, and the atmosphere turns cold.
Generated video
<video src="./assets/demos/dialogue-scene.mp4" controls width="720"></video>
View video file
View the skill output
Example 4: 30-second original urban marriage argument — dense Korean dialogue
What it tests: 30 seconds of two-person native Korean dense dialogue, interruptions and pauses, dual performance tracks for speaker and listener, voice continuity, and the emotional turn as the protective layer of anger cracks open.
Original plot
A late-night Seoul apartment. The husband comes home and tells his wife he has applied for a transfer to Busan and leaves next month. What truly angers the wife isn't the move — it's that her husband once again didn't ask her opinion. The two move from rapid argument to the sacrifices each has made over the years, and the wife finally asks: "You should have asked first whether I still want to live with you."
How it was invoked
Use $cinematic-video-prompt-engineer to create an original 30-second urban marriage argument scene. Late night in a Seoul apartment; a couple erupts into conflict because the husband applied for a relocation without telling his wife, using native Korean dense dialogue. Don't mechanically compress the lines; allow reasonable interruptions, brief overlaps, and pace changes, but the lip-sync, speaker identity, listener reactions, and emotional progression must stay clear. The first half is defensive arguing; the second half gradually exposes the long-ignored pain in the marriage, and the ending keeps a lingering silence.
Generated video
<video src="./assets/demos/korean-marriage-argument-30s.mp4" controls width="720"></video>
View video file
View the skill output
Changelog
Only the three most recent updates are kept here.
v2.0.0 · Task-specific capabilities (2026-12-18)
Reworked workflow: separates the current deliverable stage, production path, and output detail level. Supports standalone prompt review, storyboard design, ordered keyframes, and blocking previz.
Distinguishes story continuation, opening prequels, same-shot extension, and local edits; adds final-video diagnosis, minimal-scope repair, and test-shoot plans.
Strengthened speaker attribution, voice-over, eyeline, contact outcomes, and sound continuity across cuts. Default single-clip cap of 30s, with longer timelines when explicitly requested.
v1.9.7 · Self-update, keyframes & performance repair (2026-12-03)
Adds "update yourself": backup before updating, verify after updating. Separates scene base images from narrative keyframes; adds methods for misread performances and repair.
v1.9.6 · Narrative continuity & reference-image evidence (2026-11-30)
Controls the language of prompt, dialogue, and on-screen text separately; checks cross-shot action, character, and prop states against the actual last frame and reference assets.
Files & feedback
Entry
Purpose
SKILL.md
Task selection, deliverable stages, duration, and self-update rules
Director modules
Performance, blocking, action, transitions, sound, and lighting
Reference roles
Storyboards, ordered keyframes, video and audio references
Continuation workflow
Opening prequels, ending extensions, and next scenes
Review & repair
Evidence, local edits, prompt revisions, and test shoots
Evaluation cases
Maintenance checks for outputs and workflow boundaries
Feedback on this English edition (translation, wording, page layout): open an issue in this fork. Please include the original request, the actual input, the target model, and the first moment where the expected and actual results diverge.
Feedback on the skill itself (rules, workflow, generation quality): open an issue in the upstream repository.
Credits
Maintainer of this English edition
walid23dz (Walid Amaidia)
GitHub: https://github.com/walid23dz
Repository: https://github.com/walid23dz/cinematic-video-prompt-engineer-skill
Original author
CyberJ0605 (赛博杰尼) — creator of Cinematic Video Prompt Engineer, its workflow, and its rule library.
Douyin: https://v.douyin.com/xWmvnWdJUS8/
X: https://x.com/Merak1990
WeChat Official Account: Newshare
Original repository: https://github.com/CyberJ0605/cinematic-video-prompt-engineer-skill
The QR code above belongs to the original author's WeChat Official Account (Newshare).
License
This project is licensed under the MIT License. You are free to use, modify, and share it, provided the original author and license notice are preserved.
