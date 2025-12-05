# A.U.R.A - Autonomous User Responsive Assistant

AI voice assistant prototype built as a CECS 451 term project.  
A.U.R.A is a real time, push to talk voice assistant that uses the OpenAI Realtime API for speech to speech interaction and is designed to be extended with modular API integrations such as Spotify.

---

## Overview

A.U.R.A (Autonomous User Responsive Assistant) is a Python based voice assistant that:

- Listens through the microphone using a push to talk flow
- Streams audio to OpenAI's GPT Realtime model
- Receives both text and audio responses from the model
- Plays back the model's audio in real time
- Demonstrates how custom logic and external APIs can be integrated
  - Example: a rule based "what time is it" feature
  - Example: a Spotify proof of concept module that fetches saved tracks

The project is intended as a proof of concept prototype, not a production system.

---

## Features

- Real time voice conversation with GPT Realtime  
- Push to talk activation for microphone input  
- Textual TUI interface running in a terminal window  
- Custom time query feature implemented in Python logic  
- Spotify proof of concept script using Spotipy and Spotify OAuth  
- PyInstaller compatible (can be built into a Windows exe)

---

