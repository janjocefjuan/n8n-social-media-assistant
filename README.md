# Social Media Assistant (n8n + Gemini)

A set of three n8n workflows that help a small shop run its social media. They write captions, sort customer comments, draft replies, and tell the owner when a post is ready. A human approves everything. Nothing is posted automatically.

This is a portfolio project. The shop is an invented barbershop, and all names, prices, hours and comments are made up. I built it to practice real automation design: triggers, AI steps, error handling and a human approval step.

[Demo video](https://www.loom.com/share/b1ebd98942994058af133bab86f22c81)

## The problem

A small barbershop has no time to write posts for Instagram, Facebook and Reels, or to answer every comment. If the owner copies from an AI chat, the captions sound generic. Replies also need care, because a wrong price or a bad answer to an angry customer is worse than no reply.

## What I built

Three workflows that all run off one Google Sheet.

**1. Social Media Assistant (captions)**
I type an idea, the platforms and a tone in the `Content` tab. When I set Status to `New`, the workflow reads the shop's Brand Voice rules and sample posts, then writes a caption for each platform I picked. The captions go back into the same row and Status becomes `Needs review`.

**2. Comment Assistant (replies)**
Fake customer comments go in the `Comments` tab. The workflow sorts each one (question, compliment, complaint, spam or other) and writes a short draft reply. It only uses facts from a `Shop Info` tab. If the answer is not there, the reply says the shop will check and get back to them. Spam gets no reply.

**3. Post Approval (notification)**
When I read a caption and set Status to `Approved`, this workflow changes it to `Ready to post` and sends me a Telegram message with the idea and the captions. I copy and post it myself.

## How the sheet is set up

| Tab | What it holds |
|---|---|
| `Content` | Idea, Platforms, Tone, Status, Instagram, Facebook, Reels |
| `Comments` | ID, Comment, Platform, Status, Category, Draft reply |
| `Brand Voice` | One cell of writing rules (title in row 1: `Rules`) |
| `Sample Post` | Example captions the AI copies the style from (title: `Captions`) |
| `Shop Info` | Hours, prices and rules, one cell (title: `Info`) |

Statuses used: `New`, `Needs review`, `Approved`, `Ready to post`, `Failed`.

## How the caption workflow runs

1. Google Sheets Trigger on the `Content` tab (row added or updated, checked every minute).
2. IF node: only continue if Status is exactly `New`.
3. Read the Brand Voice tab and the Sample Post tab. Combine the sample posts into one item.
4. Merge the row with the rules and samples, so the AI gets everything together.
5. Gemini writes a caption for each platform, as JSON.
6. Edit Fields cleans the answer and keeps a caption only if that platform was listed on the row.
7. Update row in sheet puts the captions in and sets Status to `Needs review`.
8. If the AI step fails, the error path sets Status to `Failed` and touches nothing else.

The comment workflow follows the same layout, with `Shop Info` instead of sample posts, and it matches rows on a unique `ID`.

## Design decisions

- **Rules for exact things, AI for language.** The AI writes the wording. The workflow decides which platforms get a caption, which rows run, and what the status becomes.
- **The Status column is the control.** Only rows set to `New` run. The workflow changes the status when it finishes, so the same row never runs twice.
- **A human always approves.** Drafts land in `Needs review`. Nothing is sent or posted by the workflow.
- **The AI only uses facts it is given.** Captions use only the idea. Replies use only the `Shop Info` tab. No guessing prices or hours.
- **Failures stay visible.** A failed row says `Failed` instead of quietly staying `New`, and the error path changes nothing else in the row.
- **Writing rules live in the sheet.** The Brand Voice rules, sample posts and shop facts are in their own tabs, so the owner can update them without opening n8n.

## Problems I ran into and fixed

- **A loop.** When the workflow updated a row, the trigger saw the change and started again. I fixed it with the IF node, which stops any row that is not `New`.
- **20 captions instead of 5.** With 4 rows coming in, my sheet-reading nodes ran once per row. I turned on Execute Once, so they read the sheet one time.
- **The AI wrapped its answer in a code block.** That broke the JSON parsing. I strip the wrapper before parsing.
- **The AI wrote a caption for a platform I did not pick.** I could not trust the prompt for that rule, so the workflow now enforces it.
- **The AI invented details and admitted fault.** It added words like "tonight" and wrote "that's on us" in a reply to a complaint. I added rules to the prompt and checked the results again.
- **The model I used was retired.** Gemini 2.5 Flash stopped working for my account. I switched to Gemini 3.5 Flash Lite.
- **Two error paths were wrong.** One would have blanked captions on a failure. The other had no ID, so it could not find the row. I fixed both.

## Tools

n8n Cloud, Google Sheets, Google Gemini (3.5 Flash Lite), Telegram Bot.

## How to set it up

1. Make a Google Sheet with the five tabs above and the column names exactly as shown.
2. In n8n, import the three JSON files.
3. Create credentials for Google Sheets, the Google Sheets Trigger, Gemini and Telegram. The files only contain placeholders.
4. In each Google Sheets node, pick your own sheet. In the Telegram node, enter your own chat ID.
5. Publish the workflows and add a row with Status `New` to try it.

## Limits

- The comments are simulated in a sheet. This project is not connected to Instagram or Facebook. Connecting to them would need a Meta developer app and review, which I did not do.
- Rows are matched by `Idea` in the caption workflows, so every idea must be different. The comment workflow uses `ID` instead.
- The `Failed` status only catches errors from the AI step. If the AI's answer cannot be read, the run stops and the row stays `New`.
- The triggers do not use the Columns to Watch setting. Editing a row that already says `New` can start a run, so I type Status last.
- Only captions have an approval and notification step. Comment replies stop at `Needs review`.
- The triggers check every minute, so results are not instant.
- I use a free Gemini key, so heavy use can hit rate limits.
- The output still needs a human read. The AI can pick up small stretches, like adding "this Saturday" when the idea did not say it.
