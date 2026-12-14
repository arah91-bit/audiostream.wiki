# Set up AudioStream after Docker starts

You can do the entire first-time setup in Docker Desktop and your browser. Start with one book you can already play in Audiobookshelf. That gives you a simple way to check your setup before adding an import source.

## Before opening the dashboard

1. In **Docker Desktop → Containers**, expand your project and click the individual **audiostream** container. Check that it is running. These steps use the **v0.3.1** image or later, a published port (5058 in the examples), and persistent storage mounted at **/app/data**. If someone installed Docker for you, ask them for your AudioStream web address and the Audiobookshelf web address.
2. Open Audiobookshelf in a browser. Sign in and make sure you can play a book. Write down its title and library name. If the library is empty, add and scan a book in Audiobookshelf first.
3. As an Audiobookshelf administrator, open **Settings → Users → API Keys → Create API Key**. Give it a name such as **AudioStream**, choose a user with access to the library, and copy the key into your password manager. You will paste it once during setup. [Audiobookshelf API key instructions](https://www.audiobookshelf.org/docs/documentation/server-management/api-keys/)

## Set up with clicks

1. Open the AudioStream container in Docker Desktop. Click **Files**, expand **app**, then **data**, and open **first-run-code.txt**. Copy the single line. This is the private code for claiming a new installation. If it has been more than ten minutes, click **Restart** on that container, wait for it to run, and reopen the file for a fresh code. [Docker Desktop container and file controls](https://docs.docker.com/desktop/use-desktop/container/)
2. Click the container’s published port to open AudioStream in your browser. Add **/setup** to the end of the address. For example, on the Docker computer open **http://localhost:5058/setup**. Paste the code into **One-time owner code** and click **Open dashboard**. You should see **Overview**.

   ![First-time owner sign-in screen](https://raw.githubusercontent.com/arah91-bit/audiostream/v0.3.1/docs/self-hosting/images/10-owner-access.png)

3. Click **Library & pairing**. On a narrow screen, choose it in **Dashboard section**. In **Listener URL**, enter the address people will use for AudioStream, without **/setup**. Click **Save listener URL**. For example, if your Docker computer’s home-network address is 192.168.1.50 and it publishes port 5058, enter **http://192.168.1.50:5058**. Use your computer’s actual address. On a phone, “localhost” means the phone itself.
4. On that same page, find **Audiobookshelf**. In **Server URL**, enter the address that opens Audiobookshelf, including its port if shown. The AudioStream container must be able to reach this address. If you usually open Audiobookshelf at “localhost”, use the Docker computer’s home-network address and Audiobookshelf’s published port here. Paste the key from your password manager into **API key**.
5. Click **Find libraries**. Choose the library name you wrote down. Click **Verify and save Audiobookshelf** and wait for **Audiobook library verified**. The screenshot shows an example library and address. Use your own.

   ![Library and pairing page with a verified audiobook library](https://raw.githubusercontent.com/arah91-bit/audiostream/v0.3.1/docs/self-hosting/images/09-library.png)

6. Click **Overview**. When **Setup ready** appears, click **Continue to player**. Sign in with your usual Audiobookshelf username and password. Click **Browse**, find the title you wrote down, open it and click **Play**. Listen for a few seconds and check that the timer moves.

   ![Overview with Setup ready and the Continue to player button](https://raw.githubusercontent.com/arah91-bit/audiostream/v0.3.1/docs/self-hosting/images/11-overview.png)

   ![Now Playing with a test book open](https://raw.githubusercontent.com/arah91-bit/audiostream/v0.3.1/docs/self-hosting/images/12-playing.png)

7. To listen on another device, open the saved listener address there or scan the pairing code under **Library & pairing**. Sign in with that listener’s Audiobookshelf account.

## Add an optional audiobook source

Open **/setup → Sources**. **Open Library works automatically** for book information. To import audio you also need a recording source. For example, LibriVox offers public-domain recordings. Once Docker has the import folders, enable LibriVox in **Sources**, save it, then open **On Demand** in the player. Search for a book, select a LibriVox recording, click **Import & Play**, and check that the timer advances and you hear the book. The illustrated walkthrough includes the folder mapping and how to recognize a LibriVox result. [Add an audiobook source and verify Import & Play](https://github.com/arah91-bit/audiostream/blob/main/docs/self-hosting/add-an-audiobook-source.md)

If you are preparing Docker in its graphical interface, use your file manager to create a work folder and an import destination inside your Audiobookshelf library on the same drive. In the container creation form, under **Volumes**, mount the work folder at **/imports/work** and the destination at **/imports/books**, with write access. Under **Environment variables**, set **LIBRIVOX_WORK_DIRECTORY** to **/imports/work**, **LIBRIVOX_TARGET_DIRECTORY** to **/imports/books**, and **LIBRIVOX_ABS_TARGET_DIRECTORY** to the destination as Audiobookshelf sees it (for example **/audiobooks/AudioStream**). Use the same persistent **/app/data** volume if replacing a container. These Docker settings are only needed for this source. For Spokarr, open **Sources → Spokarr**, enter its server address and service credentials, then click **Save Spokarr connection**.

## Connect optional local speech and Ollama

For ebook support, use the [source build and reader setup guide](https://github.com/arah91-bit/audiostream/blob/main/docs/self-hosting/ereader.md). The v0.3.1 image predates the reader.

If you see **Passage sync** in the owner dashboard, you can set up local services for closer passage matching between listening and reading. Both connections are optional. [Connect local speech recognition and Ollama](https://github.com/arah91-bit/audiostream/wiki/Connect-local-speech-and-Ollama).

## Set up with an AI assistant using text instead

Use a trusted assistant that can access your Docker host. Give it the container name, listener address, Audiobookshelf address, and library name. Put the API key in a private file on that host or use a secret manager the assistant can access. Keep the actual key out of chat. Copy this prompt and replace the bracketed parts.

> Configure AudioStream in Docker container [container name]. Listeners should open [AudioStream address]. Connect to Audiobookshelf at [server address]. Use the key from [private file or secret reference] and select the audiobook library named [library name]. Preserve existing settings. Read /app/data/config.json and /app/data/secrets.json locally. Look up the library ID through Audiobookshelf using the key. Merge listenerUrl, absUrl and absLibraryId into config.json, and absApiKey into secrets.json. Write each file by atomic replacement and restrict the secrets file to its owner. Keep credentials out of output. Check the accepted settings and connection in the owner dashboard or authenticated owner configuration API. Leave other sources alone. Tell me which library connected and how to play my first book.

The dashboard and the text files use the same settings. After the assistant finishes, open **/setup → Library & pairing** to check the library name. Open **Overview → Continue to player** and follow step 6 above. [Configuration files, backups and troubleshooting](https://github.com/arah91-bit/audiostream/wiki/Configuration-Backups-and-Troubleshooting)

## If a step looks different

- **There is no code file.** Check the container image version and the **Files → app → data** location. A previously claimed installation uses its existing owner session. Open **/setup** in the browser you used to claim it. The sign-in screen also gives the Docker host recovery command if that session was lost.
- **Find libraries fails or the name is missing.** Check that the server address opens Audiobookshelf, that the port belongs to Audiobookshelf, and that the user behind the key can see the audiobook library. Paste the entire key again and click **Find libraries**.
- **The player opens but the book is missing.** Sign in to Audiobookshelf as the same listener. Check that the title appears in the library you selected and plays there.
- **A phone cannot open the listener address.** Put it on the same home network for this check. Reopen **Library & pairing** and verify the saved address. For access away from home, see [Docker networking and HTTPS](https://github.com/arah91-bit/audiostream/wiki/Docker-Networking-and-HTTPS).
