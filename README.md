<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" alt="0xmp3 — security operations, detection automation, local inference" width="860">
</picture>

I build tools for security operations and for running models on my own hardware.

The pattern in everything here is the same: I did a task by hand, then wrote something that did it instead. My daily threat hunt became an agent. My chat app became something I actually own, down to the process that loads the model.

## Detection and AI security

### [soc-lab](https://github.com/0xmp3/soc-lab)

A replayable detection lab: honeypot telemetry replayed into a real Elasticsearch at 624 times realtime, four streaming detections, and a local model writing ES\|QL over it. 106 tests, stdlib only, one command to run with no downloads. The numbers are the point: 3 of 3 labelled campaigns found, 0.0 false positives per 24 hours of baseline, and a credential-stuffing rule that produced 315 false positives per day until the top-10 password list was excluded. One day, one capture, three campaigns, stated up front because that is what it is.

### [ai-soc-agent](https://github.com/0xmp3/ai-soc-agent)

A plain English security question becomes KQL against Microsoft Sentinel, the findings come back classified, and a high-confidence finding can isolate the host through Microsoft Defender for Endpoint. 39 offline tests, green in CI. The guardrails are the part worth reading: the model cannot name a table or a field that is not allowlisted, every query is priced before it is sent, containment needs a human `y`, and the isolation call is polled until the platform reports a terminal status.

## Local AI and inference

### [hearth](https://github.com/0xmp3/hearth)

A local-first chat app over llama.cpp. TypeScript and React, plus a Node manager that owns the model process, the files and the downloads. 90 unit tests, a committed retrieval eval at hit@3 86.4% over 30 questions with 8 of them unanswerable, and [`docs/security-audit.md`](https://github.com/0xmp3/hearth/blob/master/docs/security-audit.md): ten findings at `file:line`, the evidence that reproduced each one, and the fix.

### [llama-gqa-from-scratch](https://github.com/0xmp3/llama-gqa-from-scratch)

A LLaMA-style transformer in about 300 lines of PyTorch: RMSNorm, SwiGLU, RoPE, grouped-query attention and a KV cache, no `transformers` model classes. Trained on one 16 GB AMD card at 74,600 to 80,500 tokens per second, 12 GB of VRAM, then re-measured on Windows to check the code is not Linux-specific.

### [game-sprite-diffusion](https://github.com/0xmp3/game-sprite-diffusion)

A 32x32 sprite diffusion model written from scratch, 3,435,395 parameters, 24 minutes to train on 2,655 sprites. The interesting part is the measured failure: the extractor centres every crop, positional variance goes to zero, and MSE then survives only on solid rim-bounded shapes. Diversity matched the training data at a mean pairwise L1 of 0.100 against 0.114, which is what ruled mode collapse out.

I run [Strata](https://github.com/0xmp3/Strata) with DeepSeek V4.1 at 256K context on a Radeon RX 9070 XT, with the engine self-built for `gfx1201` on Windows: 91/91 targets, 0 errors, about 11.8 tokens per second sustained. The build recipe is in [issue #4519](https://github.com/Niko1221/Strata/issues/4519).

## Open source

41 merged pull requests to [RSPSApp/tsps](https://github.com/RSPSApp/tsps), a TypeScript OSRS client and server, all in November 2026. The project runs parallel agent workers under a claim and evidence protocol, so each PR carries a reproduction, the evidence that proves the fix, and an explicit list of what was not verified.

## How these are built

Every repo here has tests and CI, and the numbers in the READMEs are measurements from a run rather than estimates. Where something does not work, the README says so.
