# EMOVISION — Real-Time Neural Emotion Decoding

🚀 Deployed Link: https://emovisionn.netlify.app/

---

A real-time AI-powered emotion analyzer that uses your webcam to detect and classify your facial expressions. Built as a single-file web application using TensorFlow.js and face-api.js — no backend or server required.


## How It Works

Emovision uses a pipeline of pre-trained neural networks to analyze your face in real time:

1. **Face Detection** — The TinyFaceDetector model locates your face in the webcam feed and draws a bounding box around it.
2. **Expression classification** — During a 10-second scan, FaceExpressionNet scores detected faces across seven expression categories. Each prediction finishes before the next sample is scheduled.
3. **Aggregation** — The app averages each category over the captured face samples and displays the highest average. A scan needs 10 usable samples, or at least three spread over five seconds. If neither condition is met, the preview stays open for a retry.

The expression categories are **Happy**, **Sad**, **Angry**, **Fearful**, **Disgusted**, **Surprised**, and **Neutral**.

---

## Features

- **Real-time face detection** with a live green bounding box and a face-detected indicator
- **10-second sampling** of frames containing a detected face
- **Average model scores** displayed as percentages alongside the number of usable samples
- **Automatic camera release** when results appear, the camera fails, or the page closes
- **Full emotion breakdown** showing scores for all 7 categories, sorted by relevance
- **Animated matrix background** and a scanning-line effect for a sci-fi aesthetic
- **Zero dependencies on a backend** — all AI models are loaded from a CDN at runtime
- **Responsive layout** that works on desktop and mobile browsers

---

## Tech Stack

| Technology | Purpose |
|---|---|
| **TensorFlow.js** | Runtime for running ML models in the browser |
| **face-api.js** | Pre-trained face detection and expression recognition models |
| **HTML / CSS / JS** | Single-file frontend, no build step needed |
| **Google Fonts** | `Inter` for body text, `Fira Code` for the monospace UI elements |

---

## Getting Started

Because Emovision is a single HTML file with no build step, setup is straightforward.

**Option A — Open locally:**  
From the repository directory, run `python -m http.server 8000`. Open `http://localhost:8000` in a modern browser and allow camera access when prompted.

**Option B — Deploy to a host:**  
Upload `index.html` to a static host and open its HTTPS URL. The page downloads the versioned face-api.js browser bundle and two models from jsDelivr. Webcam frames are processed in the browser.

---

## Browser Requirements

- A modern browser with WebGL or WebAssembly support for TensorFlow.js
- A functioning webcam with permission granted to the page
- An **HTTPS** origin (or `localhost`) — the getUserMedia API will not work over plain HTTP

---

## Project Structure

```
index.html
│
├── <head>
│   └── Embedded CSS (glassmorphism UI, animations, matrix background)
│
└── <body>
    ├── Matrix rain canvas (background)
    ├── Header (title + tagline)
    ├── Main container
    │   ├── Loading screen (spinner while models download)
    │   ├── Instructions panel
    │   ├── Video feed + overlay canvas (face box drawing)
    │   ├── Progress overlay (countdown + progress bar)
    │   ├── Analysis controls (Analyze button)
    │   └── Results panel (emoji, dominant emotion, breakdown table)
    └── Inline JavaScript
        ├── CDN runtime and model loading (tinyFaceDetector, faceExpressionNet)
        ├── Camera initialization
        ├── Continuous face detection loop
        ├── 10-second analysis window (at most five predictions per second)
        ├── Score aggregation & result rendering
        └── Matrix background animation
```

---

## Possible Improvements

- Add support for **multiple simultaneous faces**
- Integrate a **emotion history chart** to track mood over time
- Add a **snapshot/screenshot** button to save the result
- Swap in a custom-trained model for higher accuracy or additional emotion categories
- Add a **dark/light theme toggle**

---

## License

This project is open source. Feel free to use, modify, and distribute it as you see fit.
