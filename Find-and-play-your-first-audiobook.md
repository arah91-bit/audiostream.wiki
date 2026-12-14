Open the listener link your server owner gave you and sign in with your Audiobookshelf account. On Android or iPhone, enter your **AudioStream server address** when the app asks where to connect. You can also use the listener link in your phone’s browser.

## Play a book from your library

1. Open **Browse** and search for the title of a book you already have in Audiobookshelf.
2. Open the book. If several recordings appear under **Edition**, compare the narrators and select the one you want.
3. Choose **Play** for the library copy. In **Now Playing**, use the chapter controls to move through the book. Reopen the same book with the same account to resume.

![Example Browse shelf with a selectable audiobook cover](https://raw.githubusercontent.com/arah91-bit/audiostream/main/docs/self-hosting/images/04-browse.png)

## Find a recording beyond your library

Unified discovery is included in [AudioStream Web v0.2.0](https://github.com/arah91-bit/audiostream/releases/tag/v0.2.0). The screenshots here use a sample book in the released web player.

1. Search by title in **Browse**. Results can include your library, Spokarr, AudiobookDB, Audnexus, LibriVox, and Hardcover, depending on your server’s settings.
2. Open the title and check the edition before choosing an action. **Save** bookmarks that recording in **Saved**. You can do this even if you only want to remember the narrator for later.
3. If a copy is available to import, choose **Import & Play** to start listening when it’s ready, or **Import & Save** to come back later. Import time depends on the source. If you leave the player during preparation, check **Saved** for progress and the ready notice.

![Example book detail with the On Demand label and Import and Play button](https://raw.githubusercontent.com/arah91-bit/audiostream/main/docs/self-hosting/images/05-on-demand.png)

## If Browse looks empty

Search for a title you can play directly in Audiobookshelf. When Spokarr returns an empty feed or temporarily limits requests, **Your library** can still show books your account can access. A category can also show matching library books. If a known title is missing, confirm you signed in to the intended server and ask the owner to check the Audiobookshelf connection and your library access.

## For server owners

Start by testing playback with one Audiobookshelf title. Then enable the sources you want listeners to search. A catalog can identify a recording even when your server has no way to import it. Google Books supplies additional book details. For import setup, choose the instructions that match your services.

- [Import public-domain LibriVox recordings](https://github.com/arah91-bit/audiostream/blob/v0.2.0/docs/self-hosting/operations.md#enable-librivox-imports)
- [Import multipart recordings through Spokarr](https://github.com/arah91-bit/audiostream/blob/v0.2.0/docs/self-hosting/operations.md#enable-multipart-spokarr-imports)
- [Use personal torrents with qBittorrent](https://github.com/arah91-bit/audiostream/blob/v0.2.0/docs/self-hosting/operations.md#acquire-personal-torrents-with-qbittorrent) or [NZBs with SABnzbd](https://github.com/arah91-bit/audiostream/blob/v0.2.0/docs/self-hosting/operations.md#enable-personal-nzb-acquisition)
- [Use a TorBox account](https://github.com/arah91-bit/audiostream/blob/v0.2.0/docs/self-hosting/operations.md#enable-torbox-account-acquisition) or [set up a separate public Prowlarr lookup](https://github.com/arah91-bit/audiostream/blob/v0.2.0/docs/self-hosting/operations.md#enable-public-prowlarr-acquisition-through-torbox)

## Read a companion ebook

Choose **Import & Read** from book details. Open **Settings → Saved → Ebooks** to return later. [Read and listen to the same book](https://github.com/arah91-bit/audiostream/wiki/Read-and-listen) for the steps to switch between a paired EPUB and its audiobook.
