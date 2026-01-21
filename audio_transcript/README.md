# Audio Transcript with Whisper

## Find Audio

I use [ListenNotes](https://www.listennotes.com/) to find the audio files of the podcast episodes. Just need to search the podcast name. If you find it, you can download the audio file in `mp3`.

## Trim Audio

Here we use `ffmpeg` to trim the audio file.

**Option A: Lossless (Instant & No Quality Loss)**
*Best for general cuts. Place `-ss` before `-i` for faster seeking.*

```bash
ffmpeg -ss 00:01:00 -i input.mp3 -t 30 -c copy output.mp3
```

**Option B: Precision (Re-encodes)**
*Best for accurate loops where frame boundaries matter.*
```bash
ffmpeg -i input.mp3 -ss 00:01:00 -t 30 output.mp3
```

### Flag Glossary

| Flag | Function |
| :--- | :--- |
| `-ss` | Start time (HH:MM:SS). |
| `-t` | Duration (seconds). |
| `-to` | End timestamp (e.g., stop at minute 2). |
| `-c copy` | Copy stream (no re-encoding). |
| `-q:a` | Variable Bitrate Audio setting. |

## Setup

My device is DGX Spark and I build a Docker image for running the Speech Transcription model.

### Build the Docker Image

First, build the Docker image with the tag `whisper`:

```bash
docker build -t whisper .
```

This will:
- Use the NVIDIA PyTorch base image
- Install ffmpeg (required for audio processing)
- Install OpenAI Whisper and its dependencies

### Run the Docker Container

After building the image, you can launch the container using:

```bash
./launch_docker.sh
```

## Usage

Once inside the container, you can use Whisper to transcribe audio files:

```bash
# Transcribe an audio file
whisper audio.mp3 --model turbo

# Transcribe with a specific language
whisper audio.mp3 --language Japanese

# Translate speech to English
whisper ./audio_files/whynottv_ep4_clip.mp3 --model large --language Chinese --task translate

# Specify output directory (default is same directory as input file)
whisper ./audio_files/whynottv_ep4_clip.mp3 --model large --language Chinese --task translate --output_dir ./output

# Or use the shorthand -o flag
whisper ./audio_files/whynottv_ep4_clip.mp3 --model large -o ./output
```

## Troubleshooting

### SHA256 Checksum Mismatch Error

If you encounter the error:
```
RuntimeError: Model has been downloaded but the SHA256 checksum does not not match. Please retry loading the model.
```

This usually means the cached model file is corrupted. To fix it:

1. Delete the corrupted model cache:
   ```bash
   rm -rf ~/.cache/whisper/
   ```

2. Or delete a specific model (e.g., for the `medium` model):
   ```bash
   rm -rf ~/.cache/whisper/medium.pt
   ```

3. Re-run the whisper command to re-download the model:
   ```bash
   whisper ./audio_files/whynottv_ep4_clip.mp3 --model medium --language Chinese --task translate
   ```

The model will be re-downloaded with the correct checksum.

For more information, see the [OpenAI Whisper repository](https://github.com/openai/whisper).
