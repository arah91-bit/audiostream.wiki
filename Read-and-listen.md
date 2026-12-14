# Read and listen to the same book

Open an EPUB or PDF in AudioStream on the web, [Android 0.1.4](https://github.com/arah91-bit/audiostream/releases/tag/android-v0.1.4) or [iPhone 0.1.1](https://github.com/arah91-bit/audiostream/releases/tag/ios-v0.1.1). You need an internet or local network connection to your AudioStream server. An offline audiobook download does not include the ebook.

## Get a book

1. Open a book from **Browse** or your library and select the recording you want.
2. Tap **Import & Read**. For a recording already in your library, AudioStream looks only for the ebook. For a new on-demand book, the ebook and audio can arrive at different times.
3. Keep the book details open to start reading when the ebook arrives. If you leave, open **Settings → Saved → Ebooks** and tap **Read** later.

If the book already shows **Read**, you can open it right away. If these controls are missing, check that you’re connected and signed in. Your server needs [ebook support enabled](https://github.com/arah91-bit/audiostream/blob/main/docs/self-hosting/ereader.md). The published v0.3.1 server image predates the reader.

<img src="https://raw.githubusercontent.com/arah91-bit/audiostream/main/docs/self-hosting/images/07-android-import-read.png" width="290" alt="Android book details with both Play and Import and Read for a book that is already in the library"> <img src="https://raw.githubusercontent.com/arah91-bit/audiostream/main/docs/self-hosting/images/07-android-reader.png" width="290" alt="Android reader showing a fictional chapter from The Lantern Map, the headphones button, chapter navigation and reading controls">

*The Android reader with a sample book. The headphones button at the top opens the recording.*

## Switch formats without losing your place

- **From audio to text**, expand Now Playing and tap the open book icon, **Read ebook**. Playback stops and the paired EPUB opens near the spoken passage.
- **From text to audio**, exit fullscreen and tap the headphones icon, **Listen**. On a paired EPUB, playback resumes near your current passage.
- **For collections**, use **Volume** to select an available book. Each book keeps its own place. When you open the reader from playback, it selects the volume that covers that part of the recording.

Your server can estimate a position from chapters and progress or use speech recognition for a closer match. Different editions, dramatizations and reordered stories can leave gaps. If you see **No matching audio position for this passage**, your place stays in the reader. Try a passage shared by both editions or reopen the audiobook from Home or its book details.

When a volume is unavailable, other volumes remain readable. Reopening a partial set after a day can start a background check for missing books.

## Make the page comfortable

| To do this | Use these controls |
| --- | --- |
| Jump to another chapter or PDF page | Tap the chapter title or page number. |
| Find text in an EPUB | Tap **Find** and choose a result. Use **Return** to go back after a jump. |
| Mark a passage in an EPUB | Open **Bookmarks** and save your current place. |
| Adjust the page | Open **Settings** for appearance and pace. EPUBs support adjustable type, margins and horizontal pages. PDFs support zoom. |
| Read hands-free | In scrolling mode, choose **Auto-scroll**. Tap the page to pause. |
| Show fewer controls | Choose **Fullscreen**. Tap the page to reveal the controls again. |
| Read at a set pace | Choose **Speed Read** in an EPUB or on a PDF page with text that can be read in order. |

PDFs remember a page on this device. They don’t sync individual passages to audio. Bookmarks and display preferences also stay in the app or browser where you set them. Clearing app or site data can remove them.

## If an ebook doesn’t arrive

Open the book details and choose **Retry ebook** after a temporary failure. **Ebook edition needs review** means the search found a candidate but couldn’t confidently match the edition. Tell the server owner which book, author and volume you selected. Only the owner can [attach a direct download to a failed request](https://github.com/arah91-bit/audiostream/blob/main/docs/self-hosting/ereader.md#recover-a-failed-import).

[Get the mobile apps](https://github.com/arah91-bit/audiostream#download-the-mobile-apps) · [Connect speech recognition](https://github.com/arah91-bit/audiostream/wiki/Connect-local-speech-and-Ollama) · [Download audio for offline listening](https://github.com/arah91-bit/audiostream/wiki/Listening-and-Offline-Downloads)
