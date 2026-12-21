# typographic-love-letter
An interactive HTML5 Canvas typographic portrait made of "I love you" in 52 languages, featuring auto-looping camera choreography, a warm spotlight lens, film grain, and custom photo upload.
Features

52 Languages & Scripts: Dynamically maps "I love you" phrases across Latin, Devanagari, Bengali, Telugu, Gujarati, Tamil, Arabic, Japanese, Korean, Thai, and more into a high-contrast monochrome portrait.

22-Second Auto-Looping Choreography: Smoothly zooms out from a macro "I love you" hero view into the full portrait, glides across EYE, LIPS, RING, and HAIR with subtle language callouts, and loops seamlessly.

Interactive Camera & Spotlight: Hover to guide a warm glowing spotlight, drag to pan, scroll to zoom, or click any region button (PORTRAIT, EYE, LIPS, RING, HAIR) to focus.

Film Atmosphere: Built-in #050505 dark stage, subtle CRT scanlines, fine analog grain, and vignette overlays.

Custom Photo Support: Automatically tries loading ./truongan.jpeg or ./truongan_2.jpeg (with a built-in procedural portrait fallback) and includes a discreet UPLOAD PHOTO button to swap in any local image.

Zero Build Step: Packaged as a single self-contained HTML file (love-letter-replica.html).

Getting Started

Clone or download this repository:

git clone https://github.com/iamanoj12/love-letter-mosaic.git
cd love-letter-mosaic


(Optional) Place your portrait image in the same folder named truongan.jpeg (or truongan_2.jpeg) so it loads automatically on startup.

Open love-letter-replica.html in any modern web browser—or click UPLOAD PHOTO in the top-right corner to choose an image directly from your device.

Controls

Action

Control

Switch Focus Region

Click PORTRAIT, EYE, LIPS, RING, or HAIR below the canvas

Toggle Auto-Sequence

Click AUTO / PAUSED in the top-right corner

Upload Custom Photo

Click UPLOAD PHOTO in the top-right corner

Guide Spotlight

Move cursor / touch across the canvas

Pan & Zoom

Drag to pan, scroll wheel to zoom

Tech Stack

HTML5 Canvas (2D rendering & offscreen luminance sampling)

Vanilla JavaScript

Tailwind CSS (CDN)

Google Fonts (Cormorant Garamond, JetBrains Mono, and Noto Sans multilingual scripts)

License

MIT License — feel free to fork, customize, and share with someone special.
