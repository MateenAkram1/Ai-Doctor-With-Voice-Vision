# CuraSense: an AI doctor with voice and vision

I built CuraSense to learn how to combine speech, images and a language model in one app. You record a question and add a photo, and it replies out loud with a short opinion in the style of a doctor. It needs both the recording and the photo to give an answer.

## How it works

1. `voice_of_patient.py` turns the recording into text with Whisper (`whisper-large-v3`) on Groq.
2. `brain.py` sends that text and the image to a vision model on Groq.
3. `voice_of_doc.py` turns the answer into speech with gTTS and plays it.
4. `gradio_app.py` puts these together in a web page.

## Built with

Python, Gradio, the Groq API and gTTS.

## Setup

You need a Groq API key and an internet connection.

```bash
git clone https://github.com/MateenAkram1/Ai-Doctor-With-Voice-Vision.git
cd Ai-Doctor-With-Voice-Vision
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install SpeechRecognition playsound==1.2.2
```

The last line adds two packages that the code imports but `requirements.txt` does not list. On macOS, also run `pip install pyobjc-framework-Cocoa` so the reply can be played.

Create a `.env` file in the project folder that sets `GROQ_API_KEY`.

## Run

```bash
python gradio_app.py
```

Open the local address it prints. The spoken reply plays on the computer running the app, not in the browser.

## Status

This is a learning project and not medical advice: the answers come from a general-purpose model, not one trained to diagnose disease. The vision model named in the code, `meta-llama/llama-4-scout-17b-16e-instruct`, was retired by Groq for free and developer accounts in July 2026. On those accounts, change the model name in `gradio_app.py` to a vision model Groq currently offers.
