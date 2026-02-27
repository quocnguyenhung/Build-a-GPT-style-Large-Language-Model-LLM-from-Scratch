# Tiny GPT – Transformer in the Browser

A **tiny GPT-style transformer** that runs entirely in the browser using [Pyodide](https://pyodide.org/) (Python + NumPy compiled to WebAssembly). Same building blocks as full-scale models (multi-head attention, causal masking, feed-forward layers, layer norm, residuals), just scaled down for teaching and demos.

## What it does

- Loads a pre-trained tiny English GPT model (`.npz` weights).
- Runs full transformer inference: embeddings → causal mask → multiple transformer blocks (attention + FFN) → final layer norm → logits.
- Generates text autoregressively with optional temperature-based sampling.
- Demonstrates long-range attention, selective attention, and simple pattern completion.

## Project structure

```
tiny-gpt-pyodide/
├── index.html      # Loads Pyodide, runs main.py, shows output
├── main.py         # Model loading + full transformer + generation
├── models/         # Put tiny_english_gpt.npz here (see below)
├── README.md
└── .gitignore
```

## Run locally

1. **Add the model**  
   Place your pre-trained weights at `models/tiny_english_gpt.npz`. The app expects this file; see `models/README.md` for details.

2. **Serve the project** (required; Pyodide and `pyfetch` need HTTP)  
   From the project root:

   ```bash
   # Python
   python -m http.server 8000

   # or Node (npx serve)
   npx serve . -p 8000
   ```

3. **Open in a browser**  
   Go to `http://localhost:8000` (or `http://localhost:8000/index.html`).

The first load can take a while while Pyodide and NumPy download; after that, the script runs and prints the demo generations to the page.

## Pushing to GitHub

1. **Create a new repo on GitHub**  
   On [github.com](https://github.com/new), create a repository (e.g. `tiny-gpt-pyodide`). Do **not** add a README, .gitignore, or license if you want to use the ones in this project.

2. **Initialize git and push** (from the project folder):

   ```bash
   cd tiny-gpt-pyodide
   git init
   git add .
   git commit -m "Initial commit: Tiny GPT transformer in the browser (Pyodide)"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/tiny-gpt-pyodide.git
   git push -u origin main
   ```

   Replace `YOUR_USERNAME` and `tiny-gpt-pyodide` with your GitHub username and repo name.

3. **Optional – use SSH**  
   If you use SSH keys:

   ```bash
   git remote add origin git@github.com:YOUR_USERNAME/tiny-gpt-pyodide.git
   git push -u origin main
   ```

The `.gitignore` excludes `*.npz` and `models/*.npz`, so the large model file is not committed. Anyone who clones the repo should add their own `models/tiny_english_gpt.npz` as described in `models/README.md`.

## License

Use and adapt as you like; consider adding a LICENSE file if you want to specify terms.
# Build-a-GPT-style-Large-Language-Model-LLM-from-Scratch
