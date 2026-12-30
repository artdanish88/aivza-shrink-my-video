# The nine prompts, word for word

The tool was made with Claude on 30 December 2026. Each prompt is printed exactly as it was typed. Before each one: what was wrong at that moment.

## Prompt 1 of 9

**What was wrong before:** Nothing yet. This is the first order.

```text
Build me one HTML file that makes my videos smaller, so I can send them on WhatsApp, Discord or email. I drop a video in, choose "looks the same" or a size in MB, and save a smaller MP4 with its sound. Everything runs on my own computer: no upload, no account, no watermark, nothing to install. It must work offline when I double-click the file. I'm a beginner, so keep it simple and show me before and after.
```

## Prompt 2 of 9

**What was wrong before:** Version 1 worked at the first try, offline, by double click (4 of 4 normal clips, picture and sound). But colours changed in the cartoon and in the slides, a simulated phone clip came out on its side, a trimmed clip got its cut part back, 5 MB became 5.07 MB, "looks the same" smeared the rain, an HEVC clip was refused and a WebM was refused. First the colours: the dark parts had turned black. The file says "full range" (0 to 255) in its header, the page did not read that note, so black and white were pushed too far.

```text
The colours changed. In the small video the dark parts are just black and I can't see what is in them. Make it look like the original.
```

## Prompt 3 of 9

**What was wrong before:** Phones store the picture sideways with a small "turn me" note. The page threw the note away. (The colours were still not fixed, but nobody had seen that yet: see prompt 5.)

```text
My phone video comes out lying on its side. Please fix that.
```

## Prompt 4 of 9

**What was wrong before:** A quick trim only hides the start with a note in the file. The page ignored the note, so the part that had been cut off came back.

```text
I had cut the start off one video. In the small version the cut part is back and the sound no longer fits. Please fix that.
```

## Prompt 5 of 9

**What was wrong before:** Prompt 2 had not fixed the colours. The page now read the note, but the browser threw the incomplete note away when it wrote the new file. Inside the page before and after looked alike, because Edge with the graphics card off showed the original too dark as well. Only opening the saved file in another player showed it. Prompt 5 filled in the note completely.

```text
The dark parts are still black when I open the saved file in another player.
```

## Prompt 6 of 9

**What was wrong before:** The size was planned before the work and never checked after it, so 5 MB became 5.07 MB.

```text
I asked for 5 MB and got 5.07 MB. It must never be bigger than the number I pick. And if my video is already small enough, just tell me.
```

## Prompt 7 of 9

**What was wrong before:** The page used one fixed strength for every video (0.1 bit per pixel), so the rain was smeared.

```text
"Looks the same" is not true for every video: the rain is smeared. Test a few seconds in different strengths first, compare them with the original, and take the smallest one that really looks the same. If it can't get smaller, say so.
```

## Prompt 8 of 9

**What was wrong before:** The new test was very strict, and in this browser (graphics card off) no size passed it, not even 79 MB. More megabytes did not make that clip better.

```text
My 134 MB video is only 20 seconds long and the page says it can't get smaller. That can't be right. Give me the best you can, and tell me honestly if a difference is left.
```

## Prompt 9 of 9

**What was wrong before:** The page's own test passed the 3D film clip, but a blind look at still pictures did not: it saw a visible difference.

```text
It says there is no difference, but on the girl's hair I can see one. Don't promise it, let me check it myself: same moment, original and small one side by side with a line I can pull, and a zoom.
```

## After prompt 9

Still open: an HEVC clip is refused with the graphics card off (with it on: not tested), and WebM is refused. The builder (Claude) knew the test list while writing version 1. Another run of the same prompts will give another page.
