# 🎬 YouTube Transcript to Detailed Notes Converter

An AI-powered web application that extracts transcripts from YouTube videos and generates concise, structured summaries using Google's Gemini model — all in seconds.

---

## 📋 Features

- **YouTube Transcript Extraction** – Automatically fetches the transcript from any YouTube video URL
- **AI-Powered Summarization** – Uses Gemini 1.5 Flash to summarize transcripts into key points (within 250 words)
- **Thumbnail Preview** – Displays the video thumbnail when a valid link is entered
- **Supports Multiple URL Formats** – Handles standard (`?v=`), short (`youtu.be/`), and Shorts (`/shorts/`) URLs
- **Clean Markdown Output** – Notes are rendered as structured, readable markdown

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| [Streamlit](https://streamlit.io/) | Web UI framework |
| [Google Gemini 1.5 Flash](https://ai.google.dev/) | AI summarization model |
| [youtube-transcript-api](https://pypi.org/project/youtube-transcript-api/) | Fetches YouTube video transcripts |
| [python-dotenv](https://pypi.org/project/python-dotenv/) | Environment variable management |

---

## 📁 Project Structure

```
youtube-notes-converter/
│
├── app.py               # Main Streamlit application
├── requirements.txt     # Python dependencies
├── .env                 # Environment variables (not committed)
└── README.md            # Project documentation
```

---

## ⚙️ Setup & Installation

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/youtube-notes-converter.git
cd youtube-notes-converter
```

### 2. Create a Virtual Environment (Recommended)

```bash
python -m venv venv
source venv/bin/activate       # On Windows: venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Set Up Environment Variables

Create a `.env` file in the root directory:

```env
GOOGLE_API_KEY=your_google_gemini_api_key_here
```

> 🔑 Get your API key from [Google AI Studio](https://aistudio.google.com/app/apikey)

### 5. Run the Application

```bash
streamlit run app.py
```

The app will open in your browser at `http://localhost:8501`.

---

## 🚀 Usage

1. Launch the app using the command above.
2. Paste any YouTube video URL into the input field.
3. The video thumbnail will appear as a preview.
4. Click **"Get Detailed Notes"** to generate the summary.
5. View the AI-generated notes displayed in structured markdown format.

### Supported URL Formats

```
https://www.youtube.com/watch?v=VIDEO_ID
https://youtu.be/VIDEO_ID
https://www.youtube.com/shorts/VIDEO_ID
```

---

## 📦 Requirements

```
youtube_transcript_api
streamlit
google-generativeai
python-dotenv
pathlib
```

> Install all with: `pip install -r requirements.txt`

---

## 🔐 Environment Variables

| Variable | Description |
|---|---|
| `GOOGLE_API_KEY` | Your Google Gemini API key |

> ⚠️ Never commit your `.env` file. Add it to `.gitignore`.

---

## ⚠️ Limitations

- Videos **without subtitles or auto-generated captions** will not have transcripts available.
- Transcript availability depends on the video's language and creator settings.
- Very long videos may produce large transcripts; summaries are capped at ~250 words.

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a new branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m 'Add some feature'`
4. Push to the branch: `git push origin feature/your-feature-name`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

## 🙏 Acknowledgements

- [Google Generative AI](https://ai.google.dev/) for the Gemini model
- [youtube-transcript-api](https://pypi.org/project/youtube-transcript-api/) for transcript extraction
- [Streamlit](https://streamlit.io/) for the intuitive web framework
