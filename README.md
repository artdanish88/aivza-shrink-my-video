# Shrink my video

A free tool in one HTML file that makes MP4 and MOV videos smaller on your own computer. Claude (the AI made by Anthropic) built it from a short order in plain English, and eight more orders repaired it.

**Much smaller, and in a normal look you often cannot see it. But something is always lost, so check it yourself and keep the original.**

Video about this tool: https://youtu.be/3YjMiT455bU

## What it does

- You drop a video in and pick one choice: **Looks the same** (same picture size), **20 MB** (Discord, free), **25 MB** (Email, Gmail), **64 MB** (WhatsApp) or your own number.
- It saves a smaller MP4. The sound is copied, not made again.
- It shows before and after, with a line you can pull and a zoom, so you can check the result yourself.
- No upload, no account, no watermark, nothing to install. It works with the internet switched off.

## How to open it (for beginners)

1. On this page click **shrink-my-video.html**, then the download button (the arrow above the file). Or click the green **Code** button and **Download ZIP**, then unpack it.
2. Double-click `shrink-my-video.html`. It opens in your web browser. It is a page on your own computer, not a website.
3. Drop your video on the box, or click the box to choose one.
4. Leave **Looks the same** on, or choose a size.
5. Click **Make it smaller** and wait.
6. Pull the line and zoom in. Look at hair, fine patterns and dark parts.
7. Click **Save the smaller video**. Keep your original.

## What was tested

30 December 2026, **Microsoft Edge 157 on Windows, with the graphics card switched off**, on short clips of our own (a 3D film, a cartoon, a rain scene, an AI host clip, slides, a simulated phone clip) and one 8 minute video.

| Clip | Before | "Looks the same" (version 8 or 9) |
|---|---|---|
| 3D film, 20 s | 75.8 MB | 8.52 MB |
| Cartoon, 20 s | 134.1 MB | 7.71 MB |
| Rain, 12 s | 109.5 MB | 87.1 MB (only 20 percent smaller) |

- The 8 minute video (403 MB) with the 64 MB button became 61.3 MB in 168 seconds, but the picture shrank to 640 x 360.
- With the network off, the logged test runs made 0 web requests. The file contains no web address and no upload command.
- Picture quality was judged by Claude agents looking at still pictures. No person judged it.

## What was not tested, and what does not work

- **Not tested:** Chrome, Firefox, Safari, phones, tablets, Mac, Linux, and a switched-on graphics card.
- **Not tested:** sending the small file through WhatsApp, Discord or Gmail.
- An HEVC (H.265) phone clip was **refused** ("cannot open this kind of video"). On an iPhone, Settings, Camera, Formats, Most Compatible makes new videos H.264.
- WebM files are refused.
- "Looks the same" does not mean identical. For the 3D film the judge still saw a visible difference in fine hair.
- The free command line program ffmpeg gave a smaller or better looking file than this page in most of our test clips. This page is for people who do not want to type.

## The nine prompts

All of them, word for word, with what was wrong before each one: [PROMPTS.md](PROMPTS.md). If you give the first prompt to Claude yourself, you will get a different page.

## Licence

MIT, see [LICENSE](LICENSE). Use it at your own risk and keep your original videos.
