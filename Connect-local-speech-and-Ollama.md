# Connect local speech recognition and Ollama

You can set up and test the two optional services from the AudioStream owner dashboard. Start by playing one audiobook in your normal installation. If you’re setting up for the first time, follow the [Docker quick start](https://github.com/arah91-bit/audiostream/wiki/Docker-Quick-Start).

Use this guide with an AudioStream build that shows **Passage sync** at **/setup**. The dashboard saves the sync mode for paired EPUBs in the [web and mobile readers](https://github.com/arah91-bit/audiostream/wiki/Read-and-listen). Reading, Speed Read, and listening share the latest place. A release with the older setup screen can still play audiobooks and read separately.

## Decide what to connect

| What you connect | What it gives you |
| --- | --- |
| Neither service | Audiobook playback and the reader work independently. The default **Coarse sync** estimates a place using chapter names and progress. |
| Speech recognition | **Fine sync** can transcribe a short clip and look for the spoken passage in the ebook. |
| Speech recognition and Ollama | Ollama can help choose when the transcript points to more than one similar passage. |
| Ollama only | You can verify the language model connection. Finding a spoken passage still needs a transcript or an existing match. |

The dashboard checks model and service information. During Fine sync, AudioStream sends short audio clips to the speech server and sends short text candidates to Ollama when it needs help choosing. Keep those services on your own network.

If Fine sync can’t refine a match, it can use a saved passage map or estimate a position for a whole book. In a partially matched recording, the reader skips audio jumps outside verified intervals. PDFs keep a local page number without passage sync.

## Start the local services

If you already run Speaches, the pilot voice service, or Ollama, skip the installation for that service. You need its private address and, for Speaches or Ollama, the model name.

The steps below use Docker Compose. Open a terminal on the computer running Docker and go to the folder with your AudioStream `compose.yaml`. Make a file named `compose.passage-sync.yaml` beside it. Paste this into the new file. To use speech recognition alone, you can leave the file as written and start only the speech service in the next step.

```yaml
services:
  speaches:
    image: ghcr.io/speaches-ai/speaches:latest-cpu
    environment:
      WHISPER__INFERENCE_DEVICE: cpu
      WHISPER__COMPUTE_TYPE: int8
    ports:
      - "127.0.0.1:18000:8000"
    volumes:
      - speech-models:/home/ubuntu/.cache/huggingface/hub
  ollama:
    image: ollama/ollama
    volumes:
      - ollama-models:/root/.ollama

volumes:
  speech-models:
  ollama-models:
```

This example uses your computer’s CPU. Both services share the default Docker network of the AudioStream Compose project. If AudioStream is on a custom Docker network, add the same network to the two service entries. Port 18000 lets you download and test the speech model from the Docker computer. [Docker networking and HTTPS](https://github.com/arah91-bit/audiostream/wiki/Docker-Networking-and-HTTPS) · [Speaches installation](https://speaches.ai/installation/) · [Ollama Docker instructions](https://docs.ollama.com/docker)

1. To start speech recognition, copy this command into the terminal.

   ```sh
   docker compose -f compose.yaml -f compose.passage-sync.yaml up -d speaches
   ```

2. In Docker Desktop, wait for **speaches** to show as running. Download the speech model from the same computer. On Windows use `curl.exe` in place of `curl`.

   ```sh
   curl -fsS -X POST http://127.0.0.1:18000/v1/models/Systran/faster-whisper-small
   ```

   The first download can take a few minutes. The model should appear when you open **http://127.0.0.1:18000/v1/models** on the Docker computer. [Speaches model setup](https://speaches.ai/usage/model-discovery/)

3. If you want the language model too, start Ollama and download Qwen3.

   ```sh
   docker compose -f compose.yaml -f compose.passage-sync.yaml up -d ollama
   docker compose -f compose.yaml -f compose.passage-sync.yaml exec ollama ollama pull qwen3:4b-instruct
   ```

   Wait for Ollama to report a successful download. Qwen3 is the model used in the AudioStream pilot. [Qwen3 model page](https://ollama.com/library/qwen3:4b-instruct)

## Save the connections in AudioStream

1. Open the AudioStream address you normally use and add **/setup**. Sign in as the owner and find **Passage sync**.
2. Under **Speech recognition**, choose **Speaches (Faster Whisper)**. Enter **http://speaches:8000** in **Speech server URL** and leave **Speech model** set to **Systran/faster-whisper-small**. Click **Save speech connection**. Look for **Speech model found.**
3. If you already run the pilot’s voice service, choose **Pilot voice service** instead. Enter its base address, such as **http://voice:8001** when both containers share a Docker network. Click **Save speech connection** and look for **Voice service reachable.**
4. If you started Ollama, enter **http://ollama:11434** in **Ollama server URL** and leave **Ollama model** set to **qwen3:4b-instruct**. Click **Save Ollama connection**. Look for **Ollama model found.**
5. Save **Coarse sync** to keep the no-AI preference, or save **Fine sync** to record that you prefer speech-assisted matching. With a paired EPUB, open a book, switch from **Read** to **Listen**, and check that both formats open near the same passage. **Speed Read** is in the reader menu.

For servers you already run, substitute the base URL the AudioStream server can reach. Inside an AudioStream container, **localhost** refers to AudioStream’s own container. If both services share a Docker network, use their service names as in the examples above. Keep the local services on that network or another private network.

## Check the setup or disconnect a service

- **Connection failed.** Check Docker Desktop for the running container and confirm the service name and port. If the address ends in **/api**, **/v1**, or **/stt**, remove that suffix and try saving again.
- **The model is missing.** Run the matching download step again. Check that the name you entered matches the downloaded model name exactly.
- **The model was found.** The dashboard confirms the service can list the model. To test actual speech recognition in Speaches, open **http://127.0.0.1:18000/docs** on the Docker computer. Find **POST /v1/audio/transcriptions**, click **Try it out**, choose a short recording of your own voice, enter **Systran/faster-whisper-small** for **model**, and click **Execute**. Look for your words in the response. [Speaches speech-to-text guide](https://speaches.ai/usage/speech-to-text/)
- **You want to skip local AI.** Set the preferred mode to **Coarse sync**. To disconnect a service, clear its URL and save that connection. Then return to the player and resume your audiobook as usual.
