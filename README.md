# Hand-Tracking Web Experiments

Two browser-based interactive webcam experiments inspired by TouchDesigner visuals, built using **MediaPipe**, **HTML5 Canvas**, and the **Web Audio API**. Both run directly in the browser from standalone HTML files with zero build tools or server setup required.

## Projects

### 1. Hand-Framed Echo Box (`echo_box.html`)
Creates a real-time green-screen window framed between your two hands, leaving behind a cel-shaded, color-cycling trail as you move.
* **Two-Hand Framing:** Raise both hands in front of the webcam to resize and move the bounding box dynamically.
* **Pop-Art Feedback Trail:** Isolates your silhouette inside the frame and stamps layered outlines with a shifting color palette.
* **Controls:** Bring both hands close together (or press `Space`) to clear the trail. Toggle silhouette outlines from the top-left HUD.

### 2. Air-Strummed Harp Strings (`air_harp_strings.html`)
Lets you draw glowing strings in mid-air with pinch gestures and strum them like an instrument to play synthesized notes.
* **Pinch to Anchor:** Pinch your thumb and index finger together on both hands simultaneously, stretch to position, and release to lock a glowing string in space.
* **Air Strumming & Physics:** Swipe your fingers across any active string to trigger damped string vibrations, particle sparks, and synthesized audio mapped to a Japanese pentatonic scale.
* **Voice & Controls:** Switch between **Japanese Flute** and **Koto / Harp** tones, toggle the hand skeleton overlay, pinch near a string's endpoint to delete it, or press `C` to clear all strings.

## How to Run

1. Clone or download this repository.
2. Open `echo_box.html` or `air_harp_strings.html` in a modern desktop browser (Chrome or Edge recommended).
3. Allow webcam permissions when prompted. *(Note: An internet connection is needed on first load to fetch the MediaPipe WASM models from the CDN.)*

## Tech Stack
* **Computer Vision:** MediaPipe Tasks Vision (`HandLandmarker` & `ImageSegmenter`)
* **Rendering:** HTML5 2D Canvas
* **Audio:** Native Web Audio API
