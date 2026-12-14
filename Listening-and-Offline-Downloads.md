# Listen, request books, and download for offline use

[Find and play your first audiobook](https://github.com/arah91-bit/audiostream/wiki/Find-and-play-your-first-audiobook)

Open the owner's listener link and sign in with your Audiobookshelf account.

- **Home** shows books in progress and discovery rows. Open a book to see its details.
- **Browse** searches the catalog. Choose an edition and click **Play** for a book in your library. An on-demand edition can start a request through the owner's Spokarr connection. Follow its status in **Saved**.
- **Now Playing** has chapter navigation, book progress, playback speed, and a sleep timer. Minimize the player to continue browsing.
- **Saved** holds saved books, downloads, and acquisition status. Use the queue to set up your next books.
![AudioStream Now Playing screen with book and chapter progress, transport controls, and playback speed](https://raw.githubusercontent.com/arah91-bit/audiostream/main/docs/self-hosting/images/03-now-playing.png)

## Take a book offline

1. Open the web player over HTTPS on the device you'll take with you. Localhost also works for testing on the same machine.
2. Sign in while connected, open a book you own, and choose **Download**. Keep the tab open until the player reports the book is available offline.
3. Open **Saved** and start the downloaded book. Before traveling, disconnect and verify you can reopen the player and seek chapters using that same browser profile.
4. Go online again on the same profile and account to sync pending changes. Browser downloads are local to the device and can be lost if its site data is cleared.

The published Docker release provides the web player. For public installable releases, check [GitHub Releases](https://github.com/arah91-bit/audiostream/releases).

[Source guide](https://github.com/arah91-bit/audiostream/blob/main/docs/self-hosting/listening.md)

## Read a companion ebook

Choose **Import & Read** from book details. Open **Settings → Saved → Ebooks** to return later. [Read and listen to the same book](https://github.com/arah91-bit/audiostream/wiki/Read-and-listen) for the steps to switch between a paired EPUB and its audiobook.
