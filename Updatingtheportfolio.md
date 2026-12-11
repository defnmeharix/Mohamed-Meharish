# Updating your portfolio

## Your files

- `index.html` is the website. It is a single file, so you do not need to install anything to open it.
- This guide explains how to make future changes safely.

Keep both files together somewhere you can find them. To preview the website, open `index.html` in a browser. If it is already open, reload the page after saving changes.

## What changed

- The opening leads with your operations, support, reporting, and process-improvement experience. AI is described as one tool you use.
- The projects and work history appear before the longer explanation of your approach.
- Two Windows automation projects appear near the top of the project list: File Management Automation and Windows UI Optimization.
- “What’s next” describes a wider direction across operations, IT support, reporting, service improvement, and automation.
- The portrait uses your full-color cutout. It stays visible through the opening section, fades out as it leaves while scrolling down, and fades back in as it returns while scrolling up. The fade takes about a quarter of a second and starts when only a small part of the portrait is back on screen.
- The red, yellow, and blue portrait glow is now a soft white and silver glow.

The automation project descriptions are intentionally broad because the script files were not included with the page. Once you have those files ready, add the specific tasks they perform and any screenshots or links you want to share.

## Make changes with AI

1. Make a copy of `index.html` first. Keep the original as your backup.
2. Give the copy to an AI assistant and ask for one small change at a time.
3. Ask for the complete updated HTML file, save it as `index.html`, then open it in a browser and review the change.
4. When it looks right, keep that version and make a new backup before your next edit.

You can use this request as a starting point:

> I’m not a coder. Please update the attached portfolio page to [describe one change]. Keep my contact details, project links, and existing content unless I ask you to change them. Keep the embedded portrait and its short fade-in when it returns into view while scrolling up. Keep the soft white and silver glow. Do not invent project features, results, or skills. Return the complete updated page as an `index.html` file and explain the change in plain language.

For the Windows scripts, attach the actual files and ask the AI to describe only what each script really does. You can then decide which details should appear publicly on the portfolio.

## How the portrait effect works

The portrait photo is stored inside `index.html`, so it does not depend on a separate image file. The browser watches whether the portrait is on screen and which way the page is moving. It uses that to fade the portrait out when it leaves on the way down and back in when it returns on the way up. The short timing and early start make the change finish with little scrolling. You do not need to edit the photo data or learn animation code to change the rest of the page.

If you want to change the portrait, provide the new photo with your AI request and ask it to keep this fade effect. Avoid editing the long encoded image text yourself.

## Where future edits belong

- **Words, project cards, and contact details:** the page content in `index.html`.
- **Colors, spacing, and layout:** the style rules near the top of that file.
- **Scrolling and the portrait fade:** the small interaction script near the bottom.

You can ask the AI to find and update the relevant section for you. Describe the result you want in everyday language, then reload the page in a browser to review it.
