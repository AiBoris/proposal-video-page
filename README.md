# Proposal Video Page

Version 1.0, December 17, 2026

A skill for AI agents that turns a proposal into three elements for a [Sendr](https://sendr.cello.so/s0xjHXOogu0) template:

1. Headline (a personal greeting) as text for the video section
2. Subheadline (one short statement) as text for the video section
3. Embed code for "Add section → Custom Embed"

You record the video yourself with your webcam in the Sendr Chrome extension.

Works with Claude (claude.ai, Claude Code), Codex, Cursor, Gemini CLI, Windsurf, and other agents that read the SKILL.md format.

## What's in the block

1. Your logo (optional, as a URL or an uploaded file)
2. A strong opening with a large headline, a personal note, and key numbers, followed by the process, the benefits, the deliverables, an optional timeline, pricing options with a switch, and common questions. Each point is explained in 2 to 4 sentences, the way you would explain it on a call
3. A design that looks like the work of an agency instead of an AI template: colors, fonts, and corners come from your client's website, your profile, or the default theme. Fonts load through Bunny Fonts, so no visitor data goes to Google Fonts
4. The PDF as a download with a preview: through a public link (for example Dropbox, OneDrive, iCloud, your own website, or Google Drive) or as a placeholder
5. A call to action: phone call, email, appointment, or link
6. Your contact line and privacy policy, plus terms and a legal notice if you need them

The block complements your proposal PDF instead of copying it. If you like, the skill personalizes it with your client's website, a summary of your sales call, or a link to the meeting notes (for example tl;dv, Fireflies, or Otter). The code is made for Sendr: ASCII only, adjusts its own height, under 60 KB.

## What you can expect

You get your proposal as a web page, in one finished HTML block for your Sendr page. The process, the benefits, and the prices are on one clear page, together with your personal video.

| | Quick version | Best version |
| --- | --- | --- |
| Video | spontaneous, with your webcam in the Sendr extension | with good light, a microphone, and a few notes |
| Proposal | text or notes | a finished PDF as a link |
| Personalization | none | your client's website and a summary of the sales call |
| Look | default colors | your logo and brand colors in the profile |

## Installation

**Claude (claude.ai):** download [proposal-video-page.zip](https://github.com/AiBoris/proposal-video-page/raw/download/proposal-video-page.zip) and upload it unchanged under Plugins > Add > Upload plugin (or Customize > Skills in the older layout). "Code execution and file creation" has to be on under Settings > Capabilities. Please don't use "Code > Download ZIP": that package contains the whole repository and can't be uploaded as a skill.

**Claude Code, Codex, Cursor, Gemini CLI, Windsurf:**

```bash
npx skills add AiBoris/proposal-video-page --global --copy --all
```

## How it works

1. You give the AI your proposal and, optionally, your client's website, a call summary, or a link to the meeting notes.
2. You record a video with your webcam in the Sendr Chrome extension.
3. You add the headline and subheadline to the video section and the HTML block as a Custom Embed.
4. You copy the URL of the Sendr page into your email or message.

## What you need

A [Sendr](https://sendr.cello.so/s0xjHXOogu0) account. You can test it free for 14 days.

You don't need Google Drive. On first use, the skill creates the file `proposal-page-profile.md`: in the folder "Proposal Pages" if Google Drive is connected, in the working folder in Claude Code, or as a project file in a claude.ai project. Otherwise it gives you the profile as text, and you paste it in next time. After that, it only asks for the details of the proposal at hand.

The Sendr links on this page are affiliate links.

## License

[CC BY 4.0](LICENSE) · Skill by [Boris Tomasi](https://boristomasi.com)
