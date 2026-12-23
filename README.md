# WorldForge — Action-Conditioned Diffusion Transformer (DiT)

Interactive embodied-AI world model for synthetic warehouse navigation, built as a complete **Two-Week Mid-Review Deliverable**.

## What Is Included
1. **Procedural Warehouse Dataset (`dataset/`)** — 48 episodes, 1,152 `(prev_frame, action, next_frame)` transitions across 4 warehouse color themes with strict perspective geometry and `PICK_OBJECT` / `PLACE_OBJECT` object permanence.
2. **Action-Conditioned DiT (`worldforge/dit_numpy.py` & `worldforge/dit_pytorch.py`)** — Mirrors DiT (Peebles & Xie, 2023): patch tokens (`4×4` on `32×32` → `64` spatial tokens), sinusoidal timestep + action embedding, AdaLN-Zero modulation, multi-head self-attention, GELU MLP, and cosine DDIM sampling.
3. **Real Trained Model Checkpoint (`models/worldforge_dit_trained.npz`)** — Pure-NumPy DiT (**138,544 trainable parameters**) actually trained end-to-end with AdamW + cosine LR for 35 epochs on the episode-split warehouse dataset.
4. **GPU-Ready PyTorch Scaling Path (`train_pytorch.py`)** — Drop-in PyTorch trainer for Colab / A100 / H100 scaling to higher resolutions or latent VAE tokens.
5. **FastAPI + WebRTC Streaming Server (`server/app.py`)** — Real `aiortc` WebRTC SDP offer/answer video track + WebSocket fallback + custom starting-image upload + keyboard/button controls.
6. **Interactive Browser UI (`web/index.html`)** — Side-by-side Live Stream vs. 3D Sim Reference, WASD/Arrow + E/Q controls, mode switch, theme reset, image upload, and latency telemetry.

## Quick Start
```bash
pip install -r requirements.txt

# 1. Regenerate the dataset (already pre-generated in dataset/)
python dataset/generate_dataset.py

# 2. Re-train the NumPy Action-Conditioned DiT (already trained in models/)
python train_numpy.py

# 3. Evaluate & regenerate plots
python evaluate.py

# 4. Launch the interactive WebRTC / WebSocket Studio
uvicorn server.app:app --host 0.0.0.0 --port 8000
# Open http://localhost:8000 in your browser
```

## Mid-Review Training & Evaluation Results (Verified)
- **Model**: `ActionConditionedDiTNumPy` (`138,544` parameters, `d_model=64`, `num_heads=4`, `num_layers=2`, `patch_size=4`)
- **Dataset Split**: `912` train transitions (38 eps) / `240` val transitions (10 eps) — zero temporal leakage
- **Training Convergence (35 epochs, CPU)**:
  - Epoch 01: `train_mse=0.10537` (`15.79 dB`) | `val_mse=0.07872` (`17.06 dB`)
  - Epoch 15: `train_mse=0.03305` (`20.83 dB`) | `val_mse=0.03195` (`20.98 dB`)
  - Epoch 35: `train_mse=0.02699` (`21.71 dB`) | `val_mse=0.02816` (`21.52 dB`)
  - **Best Validation Checkpoint**: `MSE = 0.02722` | **PSNR = `21.67 dB`** (`511.8 KB`)
- **Held-Out 6-Step Autoregressive DDIM Rollout (Episode #38, 8 DDIM steps)**:
  - Step 1 (`TURN_LEFT`): `18.01 dB`
  - Single-step teacher-forced mean PSNR: `16.89 dB`
  - 6-step autoregressive mean PSNR: `16.03 dB`
- **Interactive Inference Latency (6 DDIM steps, CPU)**: **`17.2–18.2 ms/frame` (~55–58 FPS)**

## Two-Week Mid-Review Plan & Status
| Period | Milestone | Status |
|---|---|---|
| Week 1, Days 1–3 | Define action space, 3D warehouse geometry & object permanence rules | Completed (`warehouse_renderer.py`) |
| Week 1, Days 4–7 | Generate 48-episode dataset, episode splits, manifest & visual contact sheets | Completed (`warehouse_dataset.npz`) |
| Week 2, Days 8–10 | Implement Action-Conditioned DiT (AdaLN-Zero, MHSA, DDIM), verify gradients & train checkpoint | Completed (`worldforge_dit_trained.npz`) |
| Week 2, Days 11–14 | Build FastAPI + WebRTC (`aiortc`) server, interactive web UI, evaluate rollout & package mid-review | Completed (`server/app.py`, `web/index.html`) |

## Key Mid-Review Finding & Next Steps (Week 3–4)
In the pixel-space `32×32` CPU prototype, the DiT converges smoothly (`21.67 dB` val PSNR) and runs interactively (`~55 FPS`), while multi-step autoregressive rollout accumulates minor patch-level noise after steps 2–6. Moving to the next milestone:
1. Run `train_pytorch.py` on GPU (Colab / CUDA) with a larger dataset (`1,000+` episodes at `64×64` or `128×128`).
2. Add a pretrained **VQ-VAE / KL-VAE latent encoder** so DiT diffuses compact semantic latents instead of raw pixels.
3. Condition on a **4-frame history buffer** with noise augmentation to eliminate long-horizon autoregressive drift.
4. Connect a real **RL / imitation navigation policy** to the `/ws/stream` endpoint for closed-loop evaluation.
