---
name: proposal-video-page
description: Turns a proposal (PDF, text, or notes) into a personalized proposal page - a headline, a subheadline, and one HTML block for a Sendr page with a webcam video or voice note. Use when someone wants to create a proposal page, turn a proposal or quote into a web page, or send a proposal with a personal video message.
---

# Proposal Video Page

Version 1.0, December 17, 2026

This skill turns a proposal (PDF, text, or notes) into three elements for a Sendr template:

1. Headline (a personal greeting), as plain text
2. Subheadline (one short statement), as plain text
3. Embed code: ONE HTML block for "Add section → Custom Embed"

The headline and subheadline NEVER go into the HTML code. The user adds them to the video section in Sendr.

Core principle: the block reads like a second conversation about the offer. It complements the proposal PDF instead of copying it, and it guides the reader visually (large numbers, steps, a timeline, tabs, expandable sections). At the top there is a strong, clean hero. Below that, each point gets 2 to 4 sentences: what happens, why, and what it means for the recipient. No marketing phrases, no bare bullet points.

Design: the page should look like the work of a good design agency, not like an AI template. There is one layout (template in section 6). Colors, fonts, and corners come from the recipient's website if there is one, otherwise from the profile, otherwise from the default theme. Don't ask design questions.

Write in American English by default, in a friendly, professional, conversational tone. If the proposal is in another variety of English or another language, follow the proposal. Keep answers to the user short, and number every list. Prices, currency, and number formats always stay exactly as they are in the proposal: never add, change, or convert a currency. If the currency is unclear (for example "$" between companies in the US, Canada, and Australia), ask.

## How it works for the user

1. Give the AI the proposal and, optionally, the client's website. The AI returns the headline, the subheadline, and the HTML block.
2. Record a video with the webcam, or a voice note, in the Sendr Chrome extension.
3. Add the headline and subheadline to the video section, and the HTML block as a Custom Embed.
4. Copy the URL of the Sendr page and add it to an email or a message.

No Sendr account yet? Recommendation: https://sendr.cello.so/s0xjHXOogu0

## Start check (on first use)

Before you build anything, check once whether everything is in place. If something is missing, name exactly one line per gap with what is needed (numbered), then stop. Continue only when the user has filled the gaps or chosen to skip them. If nothing is missing, go on to step 0 without a message.

1. Profile file `proposal-page-profile.md` is missing: "Profile missing: please share your name or company, phone, email, and the URL of your privacy policy (logo and colors are optional)."
2. A required profile value is missing (name or company, privacy policy URL): name the missing value.
3. Google Drive is not connected: this is not a gap, so don't stop for it. Only add this line to the list: "This also works without Google Drive: share the PDF and logo as public links (for example Dropbox, OneDrive, iCloud, or your own website). I'll save your profile as a project file or give it to you to copy."
4. No colors in the profile and no client website: "No brand colors saved: I can use the default colors, or you can give me an accent color as a hex value."
5. The proposal is missing: "Proposal missing: please add a PDF, text, or notes."

The start check replaces the first round of questions in step 1: missing details about the proposal (for example the recipient's name) go into the same numbered list, not into a second message.

## 0. Load or create the sender profile

The profile is saved in `proposal-page-profile.md`. Google Drive is optional. Use the first location that applies:

1. Google Drive connected: in the folder "Proposal Pages".
2. Claude Code or another agent with file access: in the working folder.
3. A claude.ai project: as a project file. Output the file and ask the user to upload it to the project files once.
4. Otherwise: output the profile text in its own code block. The user copies it and pastes it into the chat next time.

Steps:

1. If the file exists (or the user pastes the profile text), read it and use the values without asking.
2. If it doesn't exist, ask for the values once (numbered) and create the profile in the right location.
3. If a value changes, update the profile in the same place (for option 4: output the updated profile text).

```markdown
# Proposal Page Profile

- Name: 
- Company: 
- Logo: (public URL, for example your own website, Dropbox, or Drive)
- Dark (hero, price card): #12352A
- Accent color (numbers, closing box): #CB3F18
- Highlight (on dark background): #FF7A4D
- Light tone (card background): #F4EFE5
- Heading font (from the Google Fonts catalog, loaded through Bunny Fonts): Bricolage Grotesque
- Text font (from the Google Fonts catalog, loaded through Bunny Fonts): Manrope
- Corners (radius in px, 0 to 32): 26
- Phone: 
- Email: 
- Privacy policy URL: 
- Terms URL (optional): 
- Legal notice URL (optional, required in some countries such as Germany, Austria, and Switzerland): 
- Reviews (optional): source, link, overall rating, and number of reviews (for example Google, 4.9 out of 5, 87 reviews)
- Testimonials (optional, 1 to 3): "Quote" - name, role, company
- References, certifications, awards (optional): 
```

Name or company is required. The privacy policy is required as a link, because the page and the video can record visits. If it is missing, ask for it in the first round of questions. Terms and legal notice are optional. If the sender is based in Germany, Austria, or Switzerland, ask for the legal notice as well.

Logo (optional): as a URL OR as an uploaded file (PNG, JPG, SVG).

1. URL: any public link (for example your own website, Dropbox, OneDrive, iCloud) can be used directly. For Dropbox, replace `?dl=0` with `?raw=1`.
2. Uploaded file with Google Drive connected: save it in the folder "Proposal Pages", set sharing to "Anyone with the link", and add it to the profile as `https://drive.google.com/thumbnail?id=FILE-ID&sz=w400`.
3. Uploaded file without Drive: use it as a data URI (`data:image/png;base64,…`) if the file is under 15 KB (the block has to stay under 60 KB). Otherwise ask for a URL.
4. No logo: the top row of the hero shows the company name with a dot in the highlight color.

The logo appears on the left in the top row of the hero, on a dark background. If the logo is dark, use the light version if there is one, otherwise the company name.

When you ask, say: "Logo as a URL or file upload (optional)".

## 1. Read the proposal

Ask only for what is missing, in ONE numbered message:

1. Name of the recipient (person and company)
2. The proposal itself, if it hasn't been shared yet
3. Optional, for personalization: the recipient's website, a summary of the sales call, or a link to the meeting notes (for example tl;dv, Fireflies, or Otter)

**Trust elements:** If the profile has none, ask once in the same message: "Trust elements (optional): a link to your reviews (for example Google, G2, Trustpilot, or Clutch) or to a page with testimonials, or 1 to 3 testimonials with name and company, client references, certifications, or awards." If the user shares a link, read the page and use only what it says: the overall rating with the number of reviews, and 2 to 3 testimonials word for word with names. Save new details in the profile so they are available for the next proposal. If the user says "none", don't ask again and note that in the profile.

Extract: the result for the recipient, the starting point, hard numbers, the process, benefits, deliverables, options with prices, add-ons, extra costs, terms, timeline, and the next step.

Don't make anything up. Every sentence in the block has to trace back to the proposal, the recipient's website, or the sales call (summary or notes). No assumptions about the recipient's situation ("you're growing", "you're losing customers") and no extra promises ("saves time", "no paperwork") unless they are in the proposal.

## 2. Optional: personalization

Use what is available. Everything here is optional. Without it, work with the proposal only.

1. **The recipient's website** (homepage, and a subpage if needed): colors (dark tone, accent, highlight, light tone), fonts, corners, wording and tone (industry terms), and an icon that fits the client. The client's tagline may be echoed at most, never used as a slogan in the headline.
2. **Summary of the sales call** (text from the user): the recipient's goals, priorities, and wording. Use them to decide the order and weight of the benefits, questions, and examples, in the recipient's own words.
3. **Link to the meeting notes** (for example tl;dv): read it if a matching connector or access is available. Otherwise ask the user to paste the summary or transcript. Use it the same way as the summary.
4. From the call, use only what the recipient said or confirmed. No quotes from third parties, no internal notes, nothing confidential (for example budgets from other vendors). Prices and deliverables always come from the proposal only.
5. Without a website: take colors, fonts, and corners from the profile, otherwise the default theme (values in the profile template).

Colors: the dark tone carries white text (hero, price card, buttons). The accent appears as large numbers on white and as the background of the closing box with white text, so it has to be strong enough. The highlight appears on the dark background (part of the headline, dot in the logo) and as a badge with dark text. The light tone is the background of the cards and has to be very light.

## 3. Write the copy

1. **Headline:** a personal greeting with the name, in the tone of the proposal, for example "Hi Anna, here's your proposal" or "Dr. Carter, here's your proposal".
2. **Subheadline:** ONE short statement with a benefit, 10 words at most.
3. **Hero in the block:** top row with the sender's logo or company name on the left and "Proposal for <Company> · <Month Year>" on the right (the date of the proposal, otherwise the current month). Headline = the concrete result in one sentence (about 14 words at most), with numbers or names from the proposal. Highlight the core of the headline (2 to 4 words) with `<em>`. No slogan, no comparison, no wordplay. Intro of 1 to 2 short sentences at most (about 25 words in total). Note: 1 to 2 personal sentences from the sender (for example thanks for the call, what the page is about) with name and company below. 3 to 4 numbers from the proposal.
4. **Conversational style, minimum length (does NOT apply to the hero):** each deliverable and answer has 2 to 4 sentences, each step and benefit 2 to 3. Sentence 1 says what happens. The others add context and reasons from the proposal: details (duration, scope, location, times), why it is done this way, and what the recipient gets from it. Fragments or bare facts ("By app.", "12 months.") are not enough. Short sentences, one thought per sentence.
5. **Use everything in the proposal:** starting point, reasons, terms (payment, duration, cancellation, rescheduling, warranty), and details of the deliverables all belong in the block, spread across steps, benefits, deliverables, and questions. If the proposal says little about a point, one clear sentence is better than padding. If it says almost nothing, leave the point out rather than inventing content.
6. **Say each fact once.** Steps explain the sequence, benefits explain the effect, deliverables explain the scope, options show the difference, and questions cover what is still open. Deliverables that belong to only one option get the option name in brackets ("Security training (Complete only)").
7. Don't give the recipient orders (no "Take a look at …"). Use statements or questions instead. Exception: button labels.
8. No negative assumptions about the recipient. Describe the starting point the way it appears in the proposal or the call.
9. **Section headings** are large, in sentence case, and phrased as a question or a short statement ("How it works", "Which option fits you best?", "What you get out of it"). Never put a small label above a heading.

## 4. Structure of the block

Sections in this order, leave out empty ones:

1. **Hero** (dark area): top row (logo or name, proposal and date on the right), headline with highlight and intro on the left, the sender's slightly rotated note on the right, and a row with 3 to 4 large numbers at the bottom. No detailed background, no reasons: the details belong in the sections below.
2. **How it works** (3 steps side by side with a large number, the timing as a small tag, and 2 to 3 sentences each).
3. **What you get out of it** (3 benefits as cards with an icon and 2 to 3 sentences each, so the row is complete). The starting point from the proposal can appear here. If there are benefits for two groups (for example the recipient and the recipient's customers), use two groups of 3 with `avs-colhead` above them.
4. **What's included** (deliverables as a numbered, expandable list, with 2 to 4 sentences in the expanded part: scope, process, why). The first deliverable is open.
5. **Timeline** (optional, only if the proposal covers several weeks or months with several deliverables): one row per deliverable, one column per month or week, bars for ongoing work, dots for single dates. Only dates that are in the proposal. Leave it out if it would only repeat the steps.
6. **Your investment / Which option fits you best?**
   - One option: the card "What you get" on the left, the dark price card on the right.
   - Several options: tabs with the price in the label ("Standard · $449"). For each option, one card "What you get" and the price card. The recommended or more comprehensive option is preselected.
   - "What you get": write the points in full ("Payroll for up to 10 employees, $25 per month for each additional employee"). Below that, if it can be calculated, the total over the full term.
   - One-time costs (setup, onboarding): in the line below the price ("per month, plus a one-time setup of $1,200"), so they are easy to see.
   - Discount: old price crossed out, deadline as a badge. Extra costs, taxes, and terms as a small line below.
   - No price in the proposal: leave the section out and explain in the questions how the price is calculated (as in the proposal).
7. **What clients say** (only if there are trust elements, otherwise leave it out): the overall rating in large type with stars, number of reviews, and source, linked. Below that, 2 to 3 testimonials as cards: the quote word for word, then name, role, and company. If a testimonial fits the recipient's industry or goal, it comes first. References, certifications, or awards go in one short line below. Don't make anything up, don't rephrase anything, and don't use testimonials without a name.
8. **Common questions** (expandable list, 3 to 5 questions, each answer 2 to 4 sentences, only with content from the proposal: extra costs, duration and cancellation, timeline, rescheduling, data privacy, what the recipient needs to provide).
9. **The full proposal as a PDF:** download button and preview of the PDF. If there is a PDF but no URL yet, use the placeholders `PDF_DOWNLOAD_LINK` and `PDF_PREVIEW_LINK`. If there is no PDF at all, leave the section out. Any public link works (for example Dropbox, OneDrive, iCloud, your own website, or Google Drive). For Google Drive (sharing set to "Anyone with the link"): `https://drive.google.com/uc?export=download&id=FILE-ID` and `https://drive.google.com/file/d/FILE-ID/preview`.
10. **Closing** (box in the accent color): a question and one sentence about the next step on the left, a dark button and a contact line on the right (name, email, and phone if available). The question doesn't repeat a section heading word for word.
11. **Footer** (always complete).

CTA target: phone `tel:` with the country code (for example `tel:+12125550123`), email `mailto:address?subject=<URL-encoded title>`, otherwise a link. The button label names the next step from the proposal in 2 to 4 words ("Book the kickoff", "Reply by email"). If the proposal has no CTA, use the email from the profile with the label "Reply to this proposal". Links in the block use `target="_top"` (mailto, tel) or `target="_blank"` (websites).

### Design rules (no AI look)

1. No small labels or kickers above headings, no headings in capital letters.
2. No gradients, no glow effects, no glass look, no grid in the background, no emojis.
3. Icons only as simple line icons in the accent color, not inside colored circles or tiles.
4. No colored side borders on cards. Cards are calm, light areas without a border.
5. Headings and numbers in the heading font, large and bold. Body text in the text font.
6. Use only the template and the building blocks. Don't add your own effects.

## 5. Technical rules (Sendr Custom Embed)

Sendr puts the block into its own iframe with a fixed height and overrides the font through `.custom-embed-content`. That is why:

1. A single block without `<html>`, `<head>`, or `<body>`. Order: font link, `<style>`, `<div class="avs">…</div>`, `<script>`.
2. Output in ASCII only: write every non-ASCII character as an HTML entity (· = `&middot;`, → = `&rarr;`, – = `&ndash;`, é = `&eacute;`, € = `&euro;`, £ = `&pound;`, curly quotes = `&ldquo;` `&rdquo;`, curly apostrophe = `&rsquo;`).
3. All classes have the prefix `avs-`. Never use "embed" or "widget" in a class name.
4. Load two fonts through Bunny Fonts (`fonts.bunny.net`, a service without tracking that offers the same fonts as Google Fonts), one for headings and one for text, and set them with `!important` (already in the template). Everything that should appear in the heading font also gets the class `avs-d` (already in the building blocks). Never use `fonts.googleapis.com`: Google receives the IP address of each visitor that way.
5. No `100vh` in the block. The script fits the height of the Sendr iframe to the content, also when sections are opened or closed.
6. Keep the block under 60,000 bytes (Sendr drops larger blocks without a message).
7. No `{{…}}` in the finished block: Sendr reads double curly braces as variables. Replace all template placeholders.
8. JavaScript: only the script from the template, nothing else (no chatbot, no tracking). If the block is not in English, translate only the button words "Preview" and "Close preview". The script handles the interactive parts: option tabs, PDF preview on click, soft reveal on scroll, and the height. Expandable sections work without a script through `<details>`.
9. No `text-transform:uppercase`. Write headings in sentence case.

## 6. Template

Keep the CSS and script unchanged and replace only the theme values: `{{DISPLAY}}` and `{{FONT}}` are the font names, `{{DISPLAYQ}}` and `{{FONTQ}}` are the same names with `+` instead of spaces, and `{{RADIUS}}` is a number without a unit. The sections go in place of `<!-- Sections, see building blocks -->`.

```html
<link rel="stylesheet" href="https://fonts.bunny.net/css?family={{DISPLAYQ}}:600,700,800|{{FONTQ}}:400,500,600,700&display=swap">
<style>
  html,body{margin:0;padding:0;background:transparent}
  .avs{--dark:{{DARK}};--accent:{{ACCENT}};--hl:{{HL}};--soft:{{SOFT}};--r:{{RADIUS}}px;--ink:#14191a;--ink2:#46504f;--muted:#65706e;--line:#e4dfd6;color:var(--ink);max-width:960px;margin:0 auto;padding:8px 0 24px;line-height:1.6;font-size:16px}
  .avs,.avs *,.custom-embed-content .avs,.custom-embed-content .avs *{font-family:"{{FONT}}",-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,Helvetica,Arial,sans-serif !important;-webkit-font-smoothing:antialiased}
  .avs .avs-d,.avs .avs-d *,.custom-embed-content .avs .avs-d,.custom-embed-content .avs .avs-d *{font-family:"{{DISPLAY}}","{{FONT}}",-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,sans-serif !important;letter-spacing:-.025em}
  .avs *{box-sizing:border-box;min-width:0}
  .avs p,.avs h2,.avs h3,.avs h4,.avs ul,.avs ol{margin:0;padding:0}
  .avs ul,.avs ol{list-style:none}

  .avs-hero{background:var(--dark);color:#fff;border-radius:var(--r);padding:36px 44px 0;overflow:hidden}
  .avs-top{display:flex;justify-content:space-between;align-items:center;gap:16px;font-size:14px;color:rgba(255,255,255,.7)}
  .avs-mark{display:flex;align-items:center;gap:10px;color:#fff;font-weight:700;font-size:15px}
  .avs-mark i{width:12px;height:12px;border-radius:50%;background:var(--hl);display:inline-block;flex:none}
  .avs-mark img{height:32px;width:auto;max-width:180px;display:block}
  .avs-hero-body{display:grid;grid-template-columns:1fr 240px;gap:40px;align-items:end;padding:56px 0 44px}
  .avs-big{font-size:46px;line-height:1.05;font-weight:800;color:#fff}
  .avs-big em{font-style:normal;color:var(--hl)}
  .avs .avs-intro{margin-top:18px;font-size:18px;line-height:1.55;color:rgba(255,255,255,.78);max-width:560px}
  .avs-note{background:var(--soft);color:var(--ink);border-radius:calc(var(--r) * .65);padding:22px;transform:rotate(2deg);box-shadow:0 18px 40px -18px rgba(0,0,0,.55)}
  .avs-note p{font-size:15px;line-height:1.5}
  .avs-note b{display:block;margin-top:12px;font-size:13px;color:var(--ink2)}
  .avs-stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));border-top:1px solid rgba(255,255,255,.16);margin:0 -44px}
  .avs-stat{padding:22px 24px 26px 44px;border-left:1px solid rgba(255,255,255,.16)}
  .avs-stat:first-child{border-left:0}
  .avs-stat b{display:block;font-size:38px;line-height:1;font-weight:800;color:#fff}
  .avs-stat span{display:block;margin-top:8px;font-size:14px;color:rgba(255,255,255,.7)}

  .avs-sec{margin-top:88px}
  .avs-sec>h3{font-size:38px;line-height:1.08;font-weight:800;max-width:700px}
  .avs .avs-lead{margin-top:12px;font-size:18px;color:var(--ink2);max-width:620px}

  .avs-flow{margin-top:32px;display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:28px}
  .avs-step{border-top:3px solid var(--dark);padding-top:18px}
  .avs-step:first-child{border-top-color:var(--accent)}
  .avs-step-n{font-size:52px;line-height:1;font-weight:800;color:var(--accent)}
  .avs-when{display:inline-block;margin-top:14px;font-size:13px;font-weight:700;color:var(--dark);background:var(--soft);border-radius:999px;padding:4px 12px}
  .avs-step h4{margin-top:10px;font-size:21px;line-height:1.2;font-weight:700}
  .avs-step p{margin-top:8px;color:var(--ink2);font-size:15px}

  .avs-grid{margin-top:28px;display:grid;grid-template-columns:repeat(auto-fit,minmax(min(270px,100%),1fr));gap:16px}
  .avs-card{background:var(--soft);border-radius:calc(var(--r) * .8);padding:28px}
  .avs-card svg{width:30px;height:30px;stroke:var(--accent);fill:none;stroke-width:2;stroke-linecap:round;stroke-linejoin:round;display:block;margin-bottom:18px}
  .avs-card h4{font-size:21px;line-height:1.2;font-weight:700}
  .avs-card p{margin-top:8px;color:var(--ink2);font-size:15px}
  .avs-colhead{font-size:15px;font-weight:700;color:var(--muted);margin:0 0 12px}

  .avs-acc{margin-top:28px;border-top:2px solid var(--ink)}
  .avs-acc details{border-bottom:1px solid var(--line)}
  .avs-acc summary{list-style:none;cursor:pointer;display:flex;align-items:center;gap:18px;padding:22px 0;font-size:21px;line-height:1.25;font-weight:700}
  .avs-acc summary::-webkit-details-marker{display:none}
  .avs-acc summary:hover{color:var(--accent)}
  .avs-num{flex:none;width:30px;font-size:22px;font-weight:800;color:var(--accent)}
  .avs-plus{margin-left:auto;flex:none;width:38px;height:38px;border-radius:50%;background:var(--soft);color:var(--dark);display:flex;align-items:center;justify-content:center;font-size:22px;font-weight:600;transition:transform .25s,background .25s,color .25s}
  .avs-acc details[open] .avs-plus{transform:rotate(45deg);background:var(--accent);color:#fff}
  .avs-acc details p{padding:0 60px 24px 48px;color:var(--ink2);max-width:760px}
  .avs-acc.avs-faq details p{padding-left:0}

  .avs-tabs{margin-top:28px;display:inline-flex;flex-wrap:wrap;gap:6px;background:var(--soft);padding:6px;border-radius:999px;max-width:100%}
  .avs-tab{border:0;background:transparent;padding:12px 22px;border-radius:999px;font-size:15px;font-weight:700;color:var(--ink2);cursor:pointer;min-height:44px}
  .avs-tab.avs-on{background:var(--dark);color:#fff}
  .avs-pane{display:none}
  .avs-pane.avs-on{display:grid;grid-template-columns:1.15fr 1fr;gap:16px;margin-top:16px;align-items:stretch}
  .avs-incl{background:var(--soft);border-radius:calc(var(--r) * .8);padding:30px}
  .avs-incl h4{font-size:20px;font-weight:700}
  .avs-check{margin-top:14px}
  .avs-check li{position:relative;padding:10px 0 10px 30px;border-bottom:1px dashed var(--line);color:var(--ink2);font-size:15px}
  .avs-check li:last-child{border-bottom:0}
  .avs-check li::before{content:"";position:absolute;left:2px;top:17px;width:12px;height:7px;border-left:2.5px solid var(--accent);border-bottom:2.5px solid var(--accent);transform:rotate(-45deg)}
  .avs-incl p{margin-top:12px;font-size:15px;font-weight:600}
  .avs-price{position:relative;background:var(--dark);color:#fff;border-radius:calc(var(--r) * .8);padding:34px;display:flex;flex-direction:column;justify-content:space-between;min-height:280px;overflow:hidden}
  .avs-price h4{font-size:20px;font-weight:700}
  .avs-what{margin-top:4px;font-size:15px;color:rgba(255,255,255,.72)}
  .avs-old{margin-top:22px;font-size:18px;color:rgba(255,255,255,.55);text-decoration:line-through}
  .avs-amount{margin-top:18px;font-size:68px;line-height:.95;font-weight:800;color:#fff}
  .avs-old+.avs-amount{margin-top:4px}
  .avs-until{margin-top:12px;font-size:14px;color:rgba(255,255,255,.72)}
  .avs-badge{position:absolute;top:22px;right:22px;background:var(--hl);color:var(--dark);font-size:12px;font-weight:700;padding:5px 12px;border-radius:999px}
  .avs-small{margin-top:16px !important;font-size:14px;color:var(--muted)}

  .avs-rating{margin-top:24px;display:flex;align-items:baseline;flex-wrap:wrap;gap:6px 14px}
  .avs-rating b{font-size:44px;line-height:1;font-weight:800}
  .avs-stars{color:#f5b301;font-size:22px;letter-spacing:2px}
  .avs-rating a{color:var(--ink2);font-size:14px}
  .avs-quote{background:var(--soft);border-radius:calc(var(--r) * .8);padding:28px}
  .avs-quote p{font-size:17px;line-height:1.55;color:var(--ink)}
  .avs-quote p::before{content:"\201C";display:block;height:34px;font-family:"{{DISPLAY}}",Georgia,serif !important;font-size:84px;font-weight:800;line-height:.9;color:var(--accent);margin-bottom:8px}
  .avs-quote span{display:block;margin-top:14px;font-size:14px;color:var(--muted)}

  .avs-plan{margin-top:28px;background:var(--soft);border-radius:calc(var(--r) * .8);padding:28px}
  .avs-row{display:grid;grid-template-columns:190px repeat(var(--n,6),1fr);align-items:center;min-height:50px;border-top:1px solid var(--line)}
  .avs-row.avs-head{min-height:0;padding-bottom:10px;border-top:0;font-size:13px;font-weight:700;color:var(--muted)}
  .avs-row>span:first-child{font-weight:600;font-size:15px}
  .avs-bar{height:12px;border-radius:999px;background:var(--dark)}
  .avs-bar.avs-a{background:var(--accent)}
  .avs-dot{width:12px;height:12px;border-radius:50%;background:var(--dark);justify-self:center}

  .avs-pdf{margin-top:28px;display:flex;gap:18px;align-items:center;flex-wrap:wrap;border:1px solid var(--line);border-radius:calc(var(--r) * .8);padding:22px 24px}
  .avs-pdf svg{width:34px;height:34px;stroke:var(--accent);fill:none;stroke-width:2;stroke-linecap:round;stroke-linejoin:round;flex:none}
  .avs-pdf-txt{flex:1 1 240px}
  .avs-pdf-txt b{font-size:17px}
  .avs-pdf-txt p{margin-top:2px;color:var(--ink2);font-size:14px}
  .avs-btn2{display:inline-block;background:var(--dark);color:#fff !important;text-decoration:none;font-weight:700;padding:13px 24px;border-radius:999px;font-size:15px}
  .avs-btn3{display:inline-block;background:transparent;color:var(--accent);font-weight:700;padding:12px 8px;font-size:15px;border:0;cursor:pointer;text-decoration:underline}
  .avs-pdfview{display:none;margin-top:14px;border-radius:calc(var(--r) * .6);overflow:hidden;border:1px solid var(--line);background:#fff}
  .avs-pdfview.avs-on{display:block}
  .avs-pdfview iframe{display:block;width:100%;height:720px;border:0}

  .avs-end{margin-top:88px;background:var(--accent);color:#fff;border-radius:var(--r);padding:48px 44px;display:grid;grid-template-columns:1.3fr 1fr;gap:36px;align-items:center}
  .avs-end h3{font-size:40px;line-height:1.05;font-weight:800}
  .avs-end p{margin-top:12px;font-size:17px;color:rgba(255,255,255,.92)}
  .avs-cta{display:block;text-align:center;background:var(--dark);color:#fff !important;text-decoration:none;font-weight:700;font-size:17px;padding:19px 28px;border-radius:999px}
  .avs-contact{margin-top:14px;text-align:center;font-size:14px;color:rgba(255,255,255,.9)}
  .avs-contact a{color:#fff}

  .avs-foot{text-align:center;color:var(--muted);font-size:12px;margin-top:40px;line-height:1.8}
  .avs-foot a{color:var(--muted)}
  .avs-credit{font-size:11px;opacity:.8}

  .avs-js .avs-rv{opacity:0;transform:translateY(18px);transition:opacity .6s ease,transform .6s ease}
  .avs-js .avs-rv.avs-in{opacity:1;transform:none}
  @media (max-width:760px){
    .avs-hero{padding:26px 22px 0}
    .avs-top span{display:none}
    .avs-hero-body{grid-template-columns:1fr;gap:28px;padding:40px 0 34px}
    .avs-big{font-size:31px;line-height:1.1}
    .avs .avs-intro{font-size:16px}
    .avs-note{transform:rotate(-1.5deg)}
    .avs-stats{margin:0 -22px;grid-template-columns:1fr 1fr}
    .avs-stat{padding:18px 22px;border-left:1px solid rgba(255,255,255,.16)}
    .avs-stat:nth-child(odd){border-left:0}
    .avs-stat:nth-child(n+3){border-top:1px solid rgba(255,255,255,.16)}
    .avs-stat b{font-size:30px}
    .avs-sec{margin-top:64px}
    .avs-sec>h3,.avs-end h3{font-size:28px}
    .avs-acc summary{font-size:18px;gap:12px}
    .avs-num{width:22px;font-size:18px}
    .avs-acc details p{padding:0 0 20px 34px}
    .avs-tabs{display:flex;border-radius:calc(var(--r) * .6)}
    .avs-tab{flex:1 1 100%;border-radius:calc(var(--r) * .5)}
    .avs-pane.avs-on{grid-template-columns:1fr}
    .avs-incl,.avs-price,.avs-card,.avs-quote{padding:24px 22px}
    .avs-amount{font-size:52px}
    .avs-plan{padding:18px 14px}
    .avs-row{grid-template-columns:repeat(var(--n,6),1fr);row-gap:8px;padding:10px 0}
    .avs-row>span:first-child{grid-column:1/-1}
    .avs-row.avs-head>span:first-child{display:none}
    .avs-end{grid-template-columns:1fr;padding:30px 22px;gap:22px}
    .avs-pdfview iframe{height:520px}
  }
  @media (prefers-reduced-motion:reduce){.avs-js .avs-rv{opacity:1;transform:none;transition:none}}
</style>
<div class="avs">
  <!-- Sections, see building blocks -->
</div>
<script>
(function(){
  var r=document.querySelector('.avs');if(!r)return;
  r.querySelectorAll('[data-avs-tab]').forEach(function(t){t.addEventListener('click',function(){
    var k=t.getAttribute('data-avs-tab');
    r.querySelectorAll('[data-avs-tab]').forEach(function(x){x.classList.toggle('avs-on',x===t)});
    r.querySelectorAll('[data-avs-pane]').forEach(function(p){p.classList.toggle('avs-on',p.getAttribute('data-avs-pane')===k)});
  })});
  var pb=r.querySelector('[data-avs-pdf]'),pv=r.querySelector('[data-avs-pdfview]');
  if(pb&&pv)pb.addEventListener('click',function(){
    var f=pv.querySelector('iframe');if(f&&!f.src)f.src=f.getAttribute('data-src');
    var on=pv.classList.toggle('avs-on');pb.textContent=on?'Close preview':'Preview';
  });
  var els=r.querySelectorAll('.avs-rv');
  if('IntersectionObserver' in window){
    r.classList.add('avs-js');
    var io=new IntersectionObserver(function(es){es.forEach(function(x){if(x.isIntersecting){x.target.classList.add('avs-in');io.unobserve(x.target)}})},{threshold:0.12});
    els.forEach(function(x){io.observe(x)});
    setTimeout(function(){els.forEach(function(x){x.classList.add('avs-in')})},6000);
  }
  /* Sendr: Custom Embed runs in an iframe with a fixed height. Fit the height to the content. */
  var frame=null;try{frame=window.frameElement}catch(x){}
  if(frame&&frame.ownerDocument){
    var d=frame.ownerDocument,s=d.createElement('style');
    frame.setAttribute('data-avs-page','');d.head.appendChild(s);
    var fit=function(){var h=Math.ceil(r.getBoundingClientRect().height)+8;
      if(h>8)s.textContent='iframe[data-avs-page]{height:'+h+'px !important;display:block;width:100% !important}.custom-embed-container>div:empty{display:none}'};
    fit();addEventListener('load',fit);
    if(window.ResizeObserver)new ResizeObserver(fit).observe(r);
    if(d.defaultView)d.defaultView.addEventListener('resize',fit);
  }
})();
</script>
```

### Building blocks

```html
<!-- Hero (always). Logo: <img src="LOGO_URL" alt="COMPANY"> instead of <i></i>COMPANY -->
<div class="avs-hero">
  <div class="avs-top"><div class="avs-mark"><i></i>SENDER COMPANY</div><span>Proposal for COMPANY &middot; MONTH YEAR</span></div>
  <div class="avs-hero-body">
    <div>
      <h2 class="avs-big avs-d">HEADLINE WITH THE <em>CORE</em> OF THE MESSAGE</h2>
      <p class="avs-intro">1 TO 2 SHORT SENTENCES</p>
    </div>
    <div class="avs-note"><p>1 TO 2 PERSONAL SENTENCES</p><b>NAME, COMPANY</b></div>
  </div>
  <div class="avs-stats">
    <div class="avs-stat"><b class="avs-d">NUMBER</b><span>LABEL</span></div>
  </div>
</div>

<!-- How it works: 3 steps -->
<div class="avs-sec avs-rv"><h3 class="avs-d">How it works</h3>
  <div class="avs-flow">
    <div class="avs-step"><div class="avs-step-n avs-d">1</div><span class="avs-when">TIMING</span><h4 class="avs-d">STEP</h4><p>2 TO 3 SENTENCES</p></div>
  </div>
</div>

<!-- Benefits: 3 cards. Two groups: one <p class="avs-colhead">HEADING</p> each with its own avs-grid -->
<div class="avs-sec avs-rv"><h3 class="avs-d">What you get out of it</h3>
  <div class="avs-grid">
    <div class="avs-card"><svg viewBox="0 0 24 24">ICON</svg><h4 class="avs-d">BENEFIT</h4><p>2 TO 3 SENTENCES</p></div>
  </div>
</div>

<!-- Deliverables: the first one is open -->
<div class="avs-sec avs-rv"><h3 class="avs-d">What's included</h3>
  <div class="avs-acc">
    <details open><summary class="avs-d"><span class="avs-num">1</span>DELIVERABLE<span class="avs-plus">+</span></summary><p>2 TO 4 SENTENCES</p></details>
  </div>
</div>

<!-- Timeline (optional). --n = number of columns. Bar: grid-column:START/span LENGTH (column 2 = first month). Dot: grid-column:COLUMN -->
<div class="avs-sec avs-rv"><h3 class="avs-d">The first six months</h3>
  <div class="avs-plan" style="--n:6">
    <div class="avs-row avs-head"><span></span><span>Jan</span><span>Feb</span><span>Mar</span><span>Apr</span><span>May</span><span>Jun</span></div>
    <div class="avs-row"><span>DELIVERABLE</span><div class="avs-bar avs-a" style="grid-column:2/span 1"></div></div>
    <div class="avs-row"><span>DELIVERABLE</span><div class="avs-bar" style="grid-column:3/span 5"></div></div>
    <div class="avs-row"><span>DATE</span><div class="avs-dot" style="grid-column:2"></div><div class="avs-dot" style="grid-column:5"></div></div>
  </div>
</div>

<!-- Options: tabs only if there are several; data-avs-tab and data-avs-pane use the same name. With one option: leave out the tabs, pane with avs-on -->
<div class="avs-sec avs-rv"><h3 class="avs-d">Which option fits you best?</h3>
  <p class="avs-lead">1 SENTENCE ON HOW THE OPTIONS DIFFER (optional)</p>
  <div class="avs-tabs">
    <button class="avs-tab" data-avs-tab="v0" type="button">NAME &middot; PRICE</button>
    <button class="avs-tab avs-on" data-avs-tab="v1" type="button">NAME &middot; PRICE</button>
  </div>
  <div class="avs-pane avs-on" data-avs-pane="v1">
    <div class="avs-incl"><h4 class="avs-d">What you get</h4><ul class="avs-check"><li>POINT</li></ul><p>TOTAL (optional)</p></div>
    <div class="avs-price">
      <div class="avs-badge">DEADLINE (only with a discount)</div>
      <div><h4 class="avs-d">NAME</h4><div class="avs-what">SHORT DESCRIPTION</div></div>
      <div><div class="avs-old">OLD PRICE (only with a discount)</div><div class="avs-amount avs-d">PRICE</div><div class="avs-until">per month, plus a one-time setup of X, or similar</div></div>
    </div>
  </div>
  <p class="avs-small">EXTRA COSTS AND TERMS</p>
</div>

<!-- Trust (only if available): quotes word for word -->
<div class="avs-sec avs-rv"><h3 class="avs-d">What clients say</h3>
  <div class="avs-rating"><b class="avs-d">RATING</b><span class="avs-stars">&#9733;&#9733;&#9733;&#9733;&#9733;</span><a href="SOURCE_URL" target="_blank" rel="noopener">NUMBER reviews on SOURCE</a></div>
  <div class="avs-grid">
    <div class="avs-quote"><p>QUOTE</p><span>NAME, ROLE, COMPANY</span></div>
  </div>
  <p class="avs-small">REFERENCES, CERTIFICATIONS (optional)</p>
</div>

<!-- Questions -->
<div class="avs-sec avs-rv"><h3 class="avs-d">Common questions</h3>
  <div class="avs-acc avs-faq">
    <details><summary class="avs-d">QUESTION<span class="avs-plus">+</span></summary><p>2 TO 4 SENTENCES</p></details>
  </div>
</div>

<!-- PDF -->
<div class="avs-sec avs-rv"><h3 class="avs-d">The full proposal as a PDF</h3>
  <div class="avs-pdf"><svg viewBox="0 0 24 24">ICON doc</svg><div class="avs-pdf-txt"><b>TITLE (PDF)</b><p>SENTENCE</p></div><div><a class="avs-btn2" href="PDF_DOWNLOAD_LINK" target="_blank" rel="noopener">Download PDF</a> <button class="avs-btn3" type="button" data-avs-pdf>Preview</button></div></div>
  <div class="avs-pdfview" data-avs-pdfview><iframe data-src="PDF_PREVIEW_LINK" title="Proposal PDF"></iframe></div>
</div>

<!-- Closing and footer (leave out phone, Terms, and Legal notice if they are not in the profile) -->
<div class="avs-end avs-rv">
  <div><h3 class="avs-d">CLOSING QUESTION</h3><p>1 SENTENCE ABOUT THE NEXT STEP</p></div>
  <div><a class="avs-cta" target="_top" href="CTA_TARGET">CTA_TEXT</a><div class="avs-contact">SENDER &middot; <a href="mailto:EMAIL" target="_top">EMAIL</a><br><a href="tel:PHONE" target="_top">PHONE</a></div></div>
</div>
<div class="avs-foot">
  <a href="PRIVACY_URL" target="_blank" rel="noopener">Privacy policy</a> &middot; <a href="TERMS_URL" target="_blank" rel="noopener">Terms</a> &middot; <a href="LEGAL_NOTICE_URL" target="_blank" rel="noopener">Legal notice</a><br>
  Page published with <a href="https://sendr.cello.so/s0xjHXOogu0" target="_blank" rel="noopener">Sendr</a><br>
  <span class="avs-credit">Skill by <a href="https://boristomasi.com" target="_blank" rel="noopener">Boris Tomasi</a></span>
</div>
```

### Icons (content for `<svg viewBox="0 0 24 24">`)

- phone: `<path d="M22 16.9v3a2 2 0 0 1-2.2 2 19.8 19.8 0 0 1-8.6-3.1 19.5 19.5 0 0 1-6-6A19.8 19.8 0 0 1 2.1 4.2 2 2 0 0 1 4.1 2h3a2 2 0 0 1 2 1.7c.1.9.4 1.8.7 2.7a2 2 0 0 1-.5 2.1L8 9.8a16 16 0 0 0 6 6l1.3-1.3a2 2 0 0 1 2.1-.4c.9.3 1.8.6 2.7.7a2 2 0 0 1 1.7 2z"/>`
- video: `<rect x="2" y="5" width="14" height="14" rx="2"/><path d="M16 10l6-4v12l-6-4z"/>`
- house: `<path d="M3 21h18M5 21V8l7-5 7 5v13M9 21v-6h6v6"/>`
- calendar: `<rect x="3" y="4" width="18" height="18" rx="2"/><path d="M16 2v4M8 2v4M3 10h18M9 16l2 2 4-4"/>`
- person: `<circle cx="12" cy="8" r="4"/><path d="M4 21c0-4 4-6 8-6s8 2 8 6"/>`
- group: `<circle cx="9" cy="8" r="3"/><circle cx="17" cy="9" r="2.5"/><path d="M3 20c0-3 3-5 6-5s6 2 6 5M15 15.5c3 0 6 1.5 6 4.5"/>`
- clock: `<circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 2"/>`
- share: `<path d="M4 12v7a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2v-7M16 6l-4-4-4 4M12 2v13"/>`
- chat: `<path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/>`
- lock: `<rect x="5" y="11" width="14" height="10" rx="2"/><path d="M8 11V7a4 4 0 0 1 8 0v4"/>`
- check: `<path d="M20 6L9 17l-5-5"/>`
- chart: `<path d="M3 3v18h18"/><path d="M7 15l4-4 3 3 5-6"/>`
- shield: `<path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/>`
- doc: `<path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><path d="M14 2v6h6M8 13h8M8 17h5"/>`
- tool: `<path d="M14.7 6.3a4 4 0 0 0-5.4 5.4L3 18l3 3 6.3-6.3a4 4 0 0 0 5.4-5.4l-2.6 2.6-2.4-.6-.6-2.4z"/>`
- star: `<path d="M12 2l3 6.5 7 .8-5.2 4.7 1.5 7L12 17.5 5.7 21l1.5-7L2 9.3l7-.8z"/>`
- camera: `<path d="M23 19a2 2 0 0 1-2 2H3a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h4l2-3h6l2 3h4a2 2 0 0 1 2 2z"/><circle cx="12" cy="13" r="4"/>`
- monitor: `<rect x="2" y="3" width="20" height="14" rx="2"/><path d="M8 21h8M12 17v4"/>`
- brush: `<path d="M18 2l4 4-10 10-4-4z"/><path d="M8 12c-3 0-5 2-5 5 0 2-1 3-1 3s5 1 7-1c2-2 2-4 2-4"/>`
- dollar: `<path d="M12 2v20M17 6.5C16 5 14.3 4.5 12 4.5c-2.8 0-5 1.3-5 3.6 0 5 10 2.6 10 7.8 0 2.3-2.2 3.6-5 3.6-2.5 0-4.3-.7-5.3-2.3"/>`
- euro: `<path d="M18 7a7 7 0 1 0 0 10M4 10h10M4 14h10"/>`
- target: `<circle cx="12" cy="12" r="9"/><circle cx="12" cy="12" r="5"/><circle cx="12" cy="12" r="1"/>`
- heart: `<path d="M20.8 4.6a5.5 5.5 0 0 0-7.8 0L12 5.7l-1-1.1a5.5 5.5 0 0 0-7.8 7.8L12 21l8.8-8.6a5.5 5.5 0 0 0 0-7.8z"/>`

## 7. Self-check before you output

1. Every sentence and every number is in the proposal, on the recipient's website, or confirmed in the sales call. The only exception is a total calculated from the prices in the proposal. No assumptions, no slogans.
2. The headline and subheadline are NOT in the HTML block.
3. Hero: top row, headline with an `<em>` highlight, intro of 1 to 2 short sentences at most, the sender's note, and 3 to 4 numbers.
4. Below that, steps and benefits have 2 to 3 sentences and deliverables and answers 2 to 4, with context and reasons. No fragments, no bare bullet points, no fact explained twice.
5. Design rules followed: no small labels or headings in capital letters, no gradients, icons without circles. Theme values from the recipient's website, the profile, or the default theme.
6. Fonts only through `fonts.bunny.net`, never through `fonts.googleapis.com` or `fonts.gstatic.com`. ASCII only, no `{{`, under 60,000 bytes, no classes with "embed" or "widget", script from the template unchanged.
7. With several options: tabs with the price in the label, exactly one option preselected.
8. Tone and spelling are consistent in the headline, subheadline, section headings, and block.
9. PDF links are set, or named as placeholders in the assumptions. The footer is complete, without empty links.
10. Reviews and testimonials appear word for word in the source or came from the user, each with a name. Without trust elements, the section is left out completely.
11. The complete HTML block is in ONE code block in the chat, not a file or download.

## 8. Handover

1. Headline as plain text (its own code block).
2. Subheadline as plain text (its own code block).
3. The HTML block in ONE code block (```html) directly in the chat, complete and in one piece, so the user can copy it with the copy button. No file, no download, no artifact, no splitting.
4. Name assumptions briefly in a numbered list (for example missing profile, PDF placeholders).
5. After that, only this short guide:
    1. Record the video with your webcam, or a voice note, in the Sendr Chrome extension.
    2. Add the headline and subheadline to the video section. Copy the HTML block with the copy button and add it as a Custom Embed. Replace the PDF placeholders with your link.
    3. Copy the URL of the Sendr page and add it to an email or a message.

## What this skill doesn't do

1. It doesn't embed or record the video: the video comes from the Sendr extension.
2. It doesn't add a chatbot or other integrations.
3. It doesn't rebuild the PDF, and it doesn't write a marketing page: a conversation instead of phrases.
4. It doesn't personalize from sources other than the website, the call summary, or the meeting notes.
5. It doesn't offer layout variations and doesn't ask design questions.
6. It doesn't invent or rephrase reviews, testimonials, or references.
