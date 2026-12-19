# AI Skin Specialist Agent

An AI-powered skincare assistant built with Python and the [Groq](https://groq.com/) vision API. It analyzes uploaded skin images alongside patient descriptions and generates concise, conversational responses designed to be converted directly into audio.

## Overview

The core logic lives in `brain_of_the_doctor.py`, which handles:
- **Image preprocessing:** Opens an uploaded image, resizes it to a maximum of `1024x1024`, converts it to `RGB` JPEG format (`quality=75`), and encodes it as a base64 string for Groq's vision API.
- **Multimodal prompting:** Combines the patient's text query with the base64-encoded image and sends it to a Groq-hosted vision model (`qwen/qwen3.8-27b` by default).
- **Audio-friendly output:** Instructs the model to respond naturally in 2–3 sentences without markdown, asterisks, or special symbols so the output can be passed straight into a Text-to-Speech (TTS) engine.
- **Video fallback:** If a video file path is passed alongside an image, the assistant notes that it cannot process video directly and relies on the uploaded image instead.

## Project Structure

```text
AI-Skin-Specialist-Agent/
├── brain_of_the_doctor.py   # Image encoding & Groq vision inference logic
├── main.py                  # Entry point (if added locally / in repo)
├── .env                     # Environment variables (not committed)
└── README.md
