# angelX 0.2.11-vision2 on deepseek/deepseek-v4.1-flash-1214

- Harness name: angelX
- Version: 0.2.11-vision2
- Model: deepseek/deepseek-v4.1-flash-1214 (DeepSeek API, `deepseek-flash` alias)
- Public Harbor link: https://hub.harborframework.com/jobs/ba8cae25-03ef-4681-9969-96ba9d118110

## Notes

Native Rust coding agent harness (`angelX`, https://github.com/newjordan/angelX) evaluated on `frontier-harness-eval/frontier-harness-eval-lite@v1.0.0` via local Harbor Docker (25 tasks x 4 attempts = 100/100 scored, 0 exceptions, 0 retries, `n_concurrent_trials=8`, `effort=max`, `max_tokens=131072`).

The job used the optional engineering prompt (`engineering_contract=1`) and the compact prompt (`compact_prompt=1`).
- Native vision support (`ANGEL_VISION_NATIVE=1`) with automatic model capability detection for `deepseek-flash` / `deepseek-v4.1` (eliminates out-of-band vision sidecar calls).
- Single-call video probing (`WxH`, `fps`, `frame_count`, `duration`), single-process batch `cv2` frame extraction, `start`/`end` windowing, and pure-Rust labeled contact-sheet stitching (`<=1280px` with burned-in `#N X.XXs fY` headers per tile).
- Verified summary: **91/100** (`91.0%` Pass@1, `95.3%` Pass@2, `96.0%` Pass@4, `20/25` tasks `4/4`), **256.1s/pass** (`233.1s` avg wall/trial), **97.58%** prompt cache hit (`55,013,242 / 56,379,520` input tokens, `2,083,623` output tokens).
