# sfumato-ai/tela#240 — review assets

Images and inputs for the MiniMax-H3 Fun ControlNet-Union PR (sfumato-ai/tela#240). This orphan branch holds no code.

- `comparisons/strip_*.png`: control | tela + CN (the PR, dense attention) | ComfyUI 0.45 + `MiniMaxH3FunControlNetApply`, frames 8 / 44 / 80 / 116.
- `comparisons/anim_*.gif`: the same three side by side, every 3rd frame (8 fps), 180 px wide per column.
- `inputs/`: the reference images, the control videos (depth / DWPose-style skeleton / Canny 100-200 rendered from a synthetic grey-box stage) and the prompts used for the renders. All characters and scenes are AI-generated and fictional.

Both sides: 640x1120, 124 frames, seed 20261203, cfg 1, Euler 20 steps (shift 12), strength 1.5, start 0, end 0.75, same weights and inputs.
