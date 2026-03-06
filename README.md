# YouTube Shorts Creator

A powerful, automated tool for generating high-quality YouTube Shorts from text stories. This project leverages AI-driven text-to-speech (TTS), GPU-accelerated video processing, and automated subtitle generation to create engaging content in minutes.

## 🚀 Features

- **Automated Video Creation**: Turn a simple text story into a fully edited 9:16 video.
- **AI Text-to-Speech**: Integrated with [Smallest AI](https://smallest.ai/) for high-quality, natural-sounding voiceovers.
- **GPU Accelerated**: Utilizes NVIDIA NVENC for lightning-fast video cropping and encoding.
- **Smart Cropping**: Automatically converts landscape background videos into the 9:16 Reels/Shorts format.
- **Subtitle Generation**: (In-progress/Integrated) Overlays engaging subtitles synced with the audio.
- **Storage Efficient**: Designed to minimize intermediate file storage while maintaining high output quality.

## 🛠️ Tech Stack

- **Language**: Python 3.11+
- **Video Processing**: [FFmpeg](https://ffmpeg.org/), [MoviePy](https://zulko.github.io/moviepy/)
- **TTS Engine**: [Smallest AI](https://smallest.ai/)
- **Environment**: Optimized for Windows with NVIDIA GPU support.

## 📋 Prerequisites

Before running the creator, ensure you have the following installed:

1. **Python 3.11.9**
2. **FFmpeg**: Must be installed and added to your system PATH (expected at `C:\FFmpeg\bin` or in standard PATH).
3. **NVIDIA GPU**: Required for `h264_nvenc` acceleration (recommended).

## ⚙️ Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-username/youtube-shorts-creator.git
   cd youtube-shorts-creator
   ```

2. **Install dependencies**:
   ```bash
   pip install smallestai moviepy aiofiles aiohttp requests
   ```

3. **API Configuration**:
   Set your Smallest AI API key in the environment or directly in the notebook:
   ```python
   os.environ["SMALLEST_API_KEY"] = "your_api_key_here"
   ```

## 📖 Usage

1. **Prepare your story**:
   - Create a directory for your topic (e.g., `kashmir`).
   - Place a text file named `topic_name.txt` inside that directory with your story.

2. **Run the Notebook**:
   - Open `ScaryShorts.ipynb`.
   - Update the `BASE_DIR` variable to your topic name:
     ```python
     BASE_DIR = "kashmir"
     ```
   - Run all cells to generate the video.

3. **Output**:
   - The final video will be saved in your topic directory as `topic_name_with_audio.mp4`.

## 📂 Project Structure

- `backgroundvideos/`: Place your satisfying/background videos here (.mp4 or .webm).
- `movies/`: Default output directory for completed projects.
- `tmp/`: Temporary directory for intermediate processing.
- `ScaryShorts.ipynb`: The main execution engine.

## 🚧 Roadmap & Improvements

- [ ] Optimize creation time to under 30 seconds for a 2-minute video.
- [ ] Implement direct upload to YouTube and Instagram APIs.
- [ ] Bulk processing for multiple stories simultaneously.
- [ ] Add "Next part on the page" call-to-action at the end of shorts.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

---
*Created with ❤️ for automated storytelling.*
