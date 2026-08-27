# Chroma Scan — Dominant Color Detection System

**Team:** 24315A0019 Hetvi Nirav Sanghvi &nbsp;|&nbsp; 24315A0035 Daksh Rao

A mini project that finds and displays the dominant colors in any image using
**RGB/HSV color spaces + K-Means clustering**, with a small Flask backend and
a plain HTML/CSS/JS frontend.

---

## How it works (for the viva)

1. The user uploads an image in the browser (frontend).
2. The image is sent to a Flask API endpoint (`/api/analyze`) as `multipart/form-data`.
3. On the backend:
   - The image is opened with **Pillow** and resized (max 200px on the longer
     side) so clustering is fast.
   - Every pixel becomes a 3D point `(R, G, B)`.
   - **K-Means clustering** (from `scikit-learn`) groups these pixels into
     `k` clusters (k = number of colors the user asked for, 2–10). The center
     of each cluster is a "dominant color".
   - Each cluster center is converted to **HEX** and **HSV** as well, so the
     result shows the same color in three different representations.
   - We count how many pixels fall into each cluster to get a **percentage**
     — i.e. how much of the image that color actually covers.
4. The backend returns JSON; the frontend renders:
   - A proportional color bar (segment width = percentage).
   - A card per color with its swatch, HEX, RGB, HSV and percentage.
   - Click any hex code to copy it.

### Why K-Means (and not just "most common pixel")
Real photos rarely repeat the exact same RGB triplet often enough to be
useful — compression noise and lighting gradients mean two visually
"identical" patches of sky might differ by a few RGB values. K-Means groups
*visually similar* pixels together first, then reports the center of each
group, which is a much better proxy for "the color a human would say is
dominant."

---

## Project structure
```
dominant-color-detector/
├── backend/
│   ├── app.py            # Flask API (clustering logic lives here)
│   └── requirements.txt
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js
└── README.md
```

## Running it

### 1. Backend
```bash
cd backend
pip install -r requirements.txt
python app.py
```
This starts the API at `http://localhost:5000`.

### 2. Frontend
Just open `frontend/index.html` directly in a browser (double-click it, or
use the "Live Server" extension in VS Code). It talks to the backend at
`http://localhost:5000` — if you run the backend on a different host/port,
update the `API_BASE` constant at the top of `frontend/script.js`.

> The backend already has CORS enabled (`flask-cors`), so opening the HTML
> file directly (or from a different local port) works fine.

---

## Possible viva/demo talking points
- Try the same image with different values of **k** (colors to extract) —
  show how a low k gives broad color families and a high k gives finer detail.
- Point out that HSV is shown alongside RGB because HSV separates *hue*
  (the color itself) from *how bright/saturated* it is — useful if you extend
  this later (e.g. filtering out near-white/near-black background colors).
- The percentage bar is a direct visualization of the K-Means cluster sizes,
  not a separate calculation — it's literally `cluster_pixel_count / total_pixels`.

## Possible extensions (if you have extra time before submission)
- Add a toggle to cluster in HSV space instead of RGB and compare results.
- Export the detected palette as a downloadable `.png` swatch strip or CSS
  variables file.
- Support pasting an image URL instead of only file upload.
