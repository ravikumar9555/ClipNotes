# ClipNotes

**Turn a YouTube lecture into a PDF with key passages, a timestamped transcript, and the slides shown on screen.**

A lecturer might explain a diagram, annotate a PDF, or walk through code without sharing the original file. Captions preserve the explanation but leave out what the lecturer pointed to. ClipNotes lets you keep both parts of the lesson and jump back to the video from the PDF.

ClipNotes is a desktop Chrome extension built with Manifest V3 and JavaScript. An optional Python service runs Whisper locally for speech recognition. No paid API key is required.

[Choose an export](#choose-an-export) · [Install](#installation) · [Set up Whisper](#local-ai-setup) · [How it works](#how-it-works) · [Troubleshooting](#troubleshooting)

## Choose an export

| Export | What you get | Play the video during capture? | Python required? |
| --- | --- | --- | --- |
| Quick caption PDF | Key passages and the available YouTube transcript, or text you paste | No | No |
| Slides PDF | Selected screenshots, one per page, with links back to the video | Yes | No |
| Complete PDF | Key passages, a Whisper transcript of the recorded audio, and selected screenshots | Yes | Yes |

**Choose Quick caption PDF** for a fast review of a captioned video. **Choose Slides PDF** if you only need the material shown on screen. **Choose the complete PDF** when you want both the explanation and the visuals, including for videos without captions.

## Example workflow

Imagine watching a database lecture where the instructor shows a table, draws a B-tree, and compares two SQL execution plans. The slides are visible only in the video.

1. Start ClipNotes before the lecture and share the YouTube tab with audio.
2. As you watch, ClipNotes looks for stable images that differ from earlier captures.
3. When the lecture ends, review the thumbnails. Keep the diagram and query plans, and deselect any unwanted frames.
4. Save the complete PDF. Read the key passages first, search the transcript for a term, or click a slide timestamp to replay that explanation.

The resulting slides are images of what was visible during playback. They retain the lecturer's annotations, along with any visible subtitles or player controls. The original PDF, hidden pages, and editable slide text are unavailable.

## Installation

1. Download and extract this repository or clone it to your computer.
2. In desktop Chrome, open `chrome://extensions/`.
3. Enable **Developer mode** and select **Load unpacked**.
4. Select the directory containing `manifest.json`. If the repository contains a nested `ClipNotes` folder, open that folder first.
5. Pin **ClipNotes** from Chrome's Extensions menu and refresh any open YouTube tabs.

There is no frontend build step. You can use captions and slide capture immediately. For speech transcription, complete the [local AI setup](#local-ai-setup).

## Using ClipNotes

### Save existing captions

1. Open a regular YouTube watch page and click the ClipNotes icon.
2. Select **Quick caption PDF**. ClipNotes tries the available caption track and then YouTube's transcript panel.
3. If caption extraction fails, expand the video description, open **Show transcript**, and select **Retry YouTube**. You can also paste a transcript and select **Create PDF**.
4. If the download does not start, select **Download PDF**. Use **Print / Save as PDF** if you prefer Chrome's print layout.

Pasted text can include timestamps such as `0:45` or `1:02:10`. Plain text also works, but ClipNotes cannot link untimed passages to precise video positions.

### Capture slides and speech

1. Pause at the point where you want to start. Choose a high video resolution and keep the whole player visible. For a complete lecture, start at the beginning.
2. Click ClipNotes. Leave **AI transcript and key passages** checked for speech recognition, or uncheck it for screenshots only.
3. Click **Share YouTube tab**. In Chrome's sharing dialog, select the same YouTube tab. Enable **Also share tab audio** for transcription.
4. Play at normal speed. Leave the ClipNotes studio open and avoid scrolling or seeking. Check the preview to confirm that you shared the right tab.
5. To save a particular diagram, pause while it is visible, return to the studio, and click **Keep this frame**.
6. Select **Finish capture** or use Chrome's **Stop sharing** control. ClipNotes also checks whether the video has ended.
7. Review the thumbnails and uncheck unwanted images. Select **Slides PDF**, or wait for transcription and choose **Save complete PDF**.

> Capture runs in real time. Only the portion played while sharing is available for speech transcription and screenshots. Keep the studio open until you save your files.

## Local AI setup

Use Python 3.11 or 3.12. Open a terminal in the directory containing `whisper_server.py`. The first two commands create an isolated environment and install dependencies. Run the third command each time you want to start the helper.

### macOS and Linux

```bash
python3 -m venv ~/clipnotes-env
~/clipnotes-env/bin/python -m pip install faster-whisper==1.2.1 av==16.1.0
~/clipnotes-env/bin/python whisper_server.py
```

### Windows PowerShell

```powershell
py -m venv "$HOME\clipnotes-env"
& "$HOME\clipnotes-env\Scripts\python.exe" -m pip install faster-whisper==1.2.1 av==16.1.0
& "$HOME\clipnotes-env\Scripts\python.exe" whisper_server.py
```

The first launch downloads the multilingual Whisper base model. Wait for **Ready** and leave the terminal open while using transcription. To check the service, visit [the local readiness endpoint](http://127.0.0.1:18766/ready). It should return `{"service": "ClipNotes"}`. Press **Ctrl+C** in the terminal to stop the helper when finished.

## How it works

```mermaid
flowchart TD
    A[YouTube watch page] --> B[Existing captions or pasted text]
    A --> C[Shared tab during playback]
    C --> D[Crop player and compare frames]
    C --> E[Record tab audio]
    E --> F[Local Whisper transcription]
    B --> G[Select key passages]
    F --> G
    D --> H[Review screenshots]
    G --> I[Generate PDF in Chrome]
    H --> I
```

### Slide detection

The extension checks the YouTube player's position and playback state roughly every 850 milliseconds. It crops the shared image to the player and builds a small 160 × 90 grayscale copy for comparison.

- **Stability** — A candidate must differ from the previous sample at fewer than 2.8% of grid positions. This helps skip transitions.
- **Duplicate filtering** — ClipNotes compares the candidate with previously saved frames and skips close matches. A point counts as changed when its brightness differs by more than 27 on a 0–255 scale.
- **Capture spacing** — Automatic captures must be more than two seconds apart in video time. The manual capture button bypasses the timing and similarity checks.
- **Image quality** — The PDF uses a larger JPEG from the player crop. The small grayscale copy is only used for comparison.

The detector measures visual changes. It cannot identify the meaning of a slide. A moving presenter can create extra frames, while a small handwritten correction can be missed.

### Speech recognition and notes

Chrome's MediaRecorder records shared tab audio as WebM/Opus. After capture, the extension sends the audio to the local Python helper. Faster-whisper runs the multilingual base model on the CPU with 8-bit computation and voice activity detection. It returns timestamped speech segments.

ClipNotes groups the transcript into readable blocks and divides candidate passages across the lecture. It scores passages using recurring words, downweights very short and promotional phrases, and selects excerpts from different sections.

**Whisper handles speech recognition. The notes are selected excerpts from the transcript.** ClipNotes does not generate new explanations, translate the lecture, or perform OCR on screenshots.

### PDF generation

The browser builds the PDF locally. Timestamp links point to the corresponding YouTube playback position. Wide frames use landscape pages, and tall frames use portrait pages. Lines containing non-ASCII characters may be stored as images in the automatic PDF, which limits text search and copying.

## Project structure

| File | Responsibility |
| --- | --- |
| `manifest.json` | Extension metadata, toolbar action, and permissions |
| `start.js` | Opens the studio for the selected tab |
| `studio.html`, `studio.js` | Tab sharing, playback checks, audio recording, frame review, and exports |
| `frames.js` | Grayscale sampling, stability checks, and duplicate detection |
| `capture.js` | Reads YouTube caption tracks or transcript panel text |
| `notes.html`, `app.js` | Quick caption export, pasted text, and print view |
| `study.js` | Timestamp parsing, transcript grouping, and passage ranking |
| `pdf.js` | PDF pages, embedded images, fonts, and timestamp links |
| `whisper_server.py` | Local readiness check and speech transcription endpoint |
| `style.css`, `icon.png` | Interface styling and extension icon |

## Permissions and privacy

| Permission or prompt | Purpose |
| --- | --- |
| `activeTab` | Access the YouTube tab where you clicked the extension |
| `scripting` | Read the player position, playback state, and available captions |
| `http://127.0.0.1/*` | Reach the local transcription helper on port 18766 |
| Chrome tab-sharing prompt | Let you select the tab whose visible content and optional audio will be captured |

The studio holds captured frames and audio in memory. The transcription helper listens on the local loopback address and receives audio only. ClipNotes does not send recordings to a hosted transcription API. Internet access is still needed for YouTube and the initial dependency and model downloads.

Review the shared tab and exported images for sensitive information. Save only content you have permission to capture. ClipNotes cannot bypass protected playback.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| Chrome cannot load the extension | Extract the ZIP and select the folder containing `manifest.json`. |
| The share button is disabled | Refresh a standard YouTube watch page, wait for the player to load, and reopen ClipNotes. |
| No audio is captured | Choose the YouTube tab in the sharing dialog and enable tab audio. |
| AI is unavailable | Keep the studio open, start the helper, check the readiness endpoint, and click **Retry local AI**. Use **Save audio backup** before closing if needed. |
| Slides are missing or repeated | Keep the whole player visible, pause on important content, use **Keep this frame**, and review the thumbnails. |
| Timestamps drift | Use normal playback speed and avoid seeking. Pause and ad detection are approximate. |
| The lecture is very long | Split it into sessions. Each session stores up to 200 frames, and the helper accepts up to 150 MiB of audio per request. |

## Testing status

Sample tests covered local Whisper transcription with synthetic speech, frame comparison, duplicate filtering, and PDF generation for slides and combined notes. Live YouTube capture has not been verified end to end. Before recording a long lecture, try a short video with two distinct slides and confirm that both screenshots, the transcript, and timestamp links appear in the exported PDF.
