# Diffusion Policy Replanning Horizon Ablation (`PushT`)

Empirical ablation study on how closed-loop replanning frequency (`n_action_steps`) affects success rate, overlap accuracy, and inference latency for **`lerobot/diffusion_pusht`** using Hugging Face LeRobot.

## Model & Setup
- **Policy**: `lerobot/diffusion_pusht` (`ResNet-18` + `SpatialSoftmax(32)` + `1D Temporal UNet w/ FiLM`, DDPM `100` steps, `horizon=16`, `n_obs_steps=2`)
- **Environment**: `PushT-v0` (2D contact-rich non-prehensile manipulation, `10 Hz`)
- **Evaluation**: Fixed seeds `1000–1009` (`n=10` episodes), Google Colab Tesla T4

## Results

| `n_action_steps` | Replan Period | Success Rate | 95% Wilson CI | Avg Max Reward | Eval Time | Speedup vs. `n=4` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 4 | 0.4 s | 30.0% (3/10) | [10.8%, 60.3%] | 0.911 | 212.8 s | 1.00× |
| **8 (default)** | **0.8 s** | **60.0% (6/10)** | **[31.3%, 83.2%]** | **0.966** | **114.0 s** | **1.87×** |
| 16 | 1.6 s | 30.0% (3/10) | [10.8%, 60.3%] | 0.944 | 68.5 s | 3.11× |

![PushT Ablation Results](ablation_results.png)

| Success (`n=8`, ep0) | Failure (`n=8`, ep8) |
| :---: | :---: |
| ![Success](success_n8_ep0.gif) | ![Failure](failure_n8_ep8.gif) |

## Key Findings
- **Latency bottleneck**: Runtime scales almost inversely with `n_action_steps`, confirming 100-step DDPM denoising dominates over physics stepping.
- **Open-loop drift (`n=16`)**: Executing all 16 predicted steps without re-observing accumulates contact error (ep8 reached `0.99995` overlap yet missed success).
- **Mode switching (`n=4`)**: Too-frequent replanning interrupts multimodal stochastic plans, reducing temporal consistency.
- **Limitation**: `n=10` yields wide confidence intervals; larger sweeps (`n≥50`) are planned as follow-up work.
