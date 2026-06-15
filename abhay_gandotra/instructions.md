# WD-CYBER-001: CyberDetective HQ Online Mystery Gaming Website

## Category
Web Development

## Project context and brief
CyberDetective HQ is a fictional online mystery gaming website for general puzzle players. The required deliverable is a browser viewable static website prototype that shows the main player flow from the home area to case lobby, case detail, investigation room, answer submission, result state, how to play steps, and leaderboard preview.

The website is a puzzle game concept only. It must not teach real hacking, account intrusion, malware use, phishing, password bypassing, or any real world cyber offense. All cases, names, clues, player names, and case details must be fictional.

## Objective
Create a static website prototype for CyberDetective HQ. The prototype must show the game flow from landing page to case lobby, investigation room, puzzle submission, and result state.

## Required technology
1. Use HTML for structure.
2. Use CSS for layout and visual styling.
3. Use vanilla JavaScript for interaction.
4. Do not use a back end.
5. Do not use a database.
6. Do not use external APIs.
7. Do not require build tools.
8. The prototype must run by opening index.html in a browser.

## Deliverables
The final worker delivery must include:

1. index.html
2. styles.css
3. script.js
4. README.txt
5. Optional local media folder only if image placeholders or icon files are used

## Required website sections
Create the following sections in index.html.

### Section 1: Home
The home section must include:

1. CyberDetective HQ as the website name.
2. Short tagline: Solve fictional digital mysteries before the timer runs out.
3. One primary Start Case button.
4. One short text block explaining that the game uses fictional clue puzzles.
5. Three feature cards named Clue Scan, Suspect Board, and Case Score.

### Section 2: Case Lobby
The case lobby must include exactly three fictional case cards:

1. Case 01: The Vanishing Arcade Token
2. Case 02: The Midnight Server Light
3. Case 03: The Locked Museum Kiosk

Each case card must show:

1. Case title.
2. Difficulty label.
3. Estimated time.
4. Clue count.
5. View Case button.

Use these values:

| Case | Title | Difficulty | Estimated time | Clues |
|---|---|---|---|---|
| 01 | The Vanishing Arcade Token | Starter | 3 minutes | 4 |
| 02 | The Midnight Server Light | Medium | 5 minutes | 5 |
| 03 | The Locked Museum Kiosk | Medium | 6 minutes | 5 |

### Section 3: Case Detail
The case detail area must show the selected case title, short case brief, difficulty label, clue count, and Begin Investigation button.

Use this brief for Case 01:

A fictional arcade prize counter lost its digital token record after closing time. Three staff members were nearby. The player must compare clues to find which staff member caused the record mismatch.

### Section 4: Investigation Room
The investigation room must include:

1. Timer display starting at 03:00.
2. Clue panel with at least four clue cards.
3. Suspect panel with exactly three fictional suspect cards.
4. Puzzle prompt.
5. Answer input.
6. Submit Answer button.
7. Hint button.

Use these clue card titles and clue texts:

| Clue title | Required clue text |
|---|---|
| Register Log | The token record changed at 9:42 PM, two minutes after the prize counter closed. |
| Camera Timestamp | The camera near the counter shows a staff badge passing the corner at 9:41 PM. |
| Token Tray Note | A handwritten note says the tray count was checked before closing. |
| Staff Schedule | Dex Rowe was assigned to the prize counter closing check. |

Use these suspect cards:

| Suspect | Role | Fictional note |
|---|---|---|
| Mira Lane | Snack counter helper | Clocked out before the prize counter check. |
| Dex Rowe | Prize counter closer | Was assigned to the token tray at closing time. |
| Jules Park | Floor guide | Was restocking posters near the front door. |

Use this puzzle prompt:

Which suspect was closest to the prize counter when the token record changed?

Use this accepted answer in JavaScript:

Dex Rowe

The answer check must trim spaces and ignore letter case.

Use this hint text:

Check who was assigned to the prize counter closing task.

### Section 5: Result Area
The result area must include:

1. Case Complete heading.
2. Score value.
3. Rank badge.
4. Correct suspect text.
5. Clue summary list.
6. Replay button.

The result state must show Correct if the submitted answer matches Dex Rowe after trimming spaces and ignoring letter case. Otherwise it must show Try Again.

Use 1000 as the score for Correct. Use 0 as the score for Try Again.

Use Sharp Eye as the rank badge for Correct. Use Case Learner as the rank badge for Try Again.

### Section 6: How to Play
The how to play section must include exactly four numbered steps:

1. Pick a case.
2. Read the clues.
3. Compare suspects.
4. Submit your answer.

### Section 7: Leaderboard Preview
The leaderboard preview must show at least five fictional player names with scores. Do not use real people names.

Use these sample entries:

| Rank | Player | Score |
|---|---|---|
| 1 | NeonOtter | 980 |
| 2 | CaseMango | 930 |
| 3 | PixelFalcon | 890 |
| 4 | MintCipher | 860 |
| 5 | OrbitPanda | 820 |

## Visual requirements
1. Use a dark detective themed interface.
2. Use neon accent highlights.
3. Use card based sections.
4. Use readable body text at 16 px or larger.
5. Use a layout that works at 1366 px desktop width.
6. Use a layout that works at 390 px mobile width.
7. Keep main buttons visible without horizontal scrolling at 390 px width.
8. Use color contrast that keeps text readable on dark backgrounds.
9. Do not place text directly over busy images.
10. Use CSS shapes, gradients, simple icons, or local placeholders for visual accents.

Use these color tokens:

| Token | Hex | Use |
|---|---|---|
| Night Base | #090F1F | Page background |
| Panel Ink | #121B31 | Cards and sections |
| Signal Cyan | #32F5FF | Primary accent |
| Badge Violet | #8C62FF | Badges and progress marks |
| Case Amber | #FFCB62 | Warnings and clue highlights |
| Text Mist | #E8F0FF | Main text |

## Interaction requirements
1. Start Case button must move the viewer to the case lobby or selected case area.
2. View Case button must show the selected case detail.
3. Begin Investigation button must show the investigation room.
4. Hint button must reveal one short hint message.
5. Submit Answer button must evaluate the answer field.
6. Replay button must reset the answer field and return to the case lobby.
7. The timer display must be visible in the investigation room.
8. The answer check must accept Dex Rowe after trimming spaces.
9. The answer check must accept Dex Rowe regardless of letter case.

## Content restrictions
1. Do not include real hacking steps.
2. Do not include malware instructions.
3. Do not include phishing instructions.
4. Do not include password bypass instructions.
5. Do not include real company names.
6. Do not include real logos.
7. Do not include gambling mechanics.
8. Do not include loot boxes.
9. Do not include payment prompts.
10. Do not collect personal information.
11. Do not include graphic violence.
12. Do not include mature content.
13. Do not use copyrighted game characters.
14. Do not use AI watermarks or stock watermarks.

## Accessibility requirements
1. Every interactive button must have readable text.
2. Images or placeholder icons must have alt text when image tags are used.
3. Form input must have a visible label.
4. Keyboard focus must remain visible.
5. Page title must describe the website.

## README requirements
The README.txt file must include:

1. Project name.
2. Short description.
3. File list.
4. Steps to open index.html locally.
5. Note that all cases are fictional.
6. Note that the prototype has no back end.

## Scope boundaries
Do not create a back end, database, user account system, payment system, multiplayer matchmaking, real cybersecurity tool, real hacking tutorial, native mobile app, app store package, or 3D game engine.

## Final delivery checklist
The delivery is complete only when the website includes index.html, styles.css, script.js, README.txt, all required sections, the required sample case content, the answer checking behavior, responsive layout behavior, accessible form labeling, and none of the restricted content.
