# Palomares AI — Public Browser Preview

Palomares AI is a browser-based prototype for running an open-weight language model locally in the user's browser. This repository contains only the public browser interface; it does not contain private CNFT/CAG research, proprietary generator designs, private operating-system code, credentials, or server-side agent infrastructure.

## What this prototype does

- Runs `onnx-community/Qwen2.5-0.5B-Instruct` through Transformers.js 3.7.2.
- Prefers WebGPU when supported and can fall back to WebAssembly.
- Keeps prompts and chat history in the browser profile's local storage on the current device.
- Provides an installable application shell and service-worker caching for the app shell.
- Does not use a Palomares-hosted inference API or require a Palomares API key.

## Important runtime details

- The first model/runtime download requires an internet connection and may be large.
- Offline app-shell access after a first visit does not guarantee offline inference: all required model and runtime assets must already be cached.
- Browser storage can be cleared by the user or browser; chat history is not synchronized across devices.
- Performance depends on browser support, available memory, device hardware, and network speed.

## Privacy and security

- Prompts and chat history are stored locally in the browser profile on the current device.
- Model/runtime assets are downloaded from the third-party providers configured in the application. Review their terms and privacy practices.
- Do not enter passwords, access tokens, API keys, confidential research, or sensitive personal information.
- This prototype has no built-in web search, GitHub write access, server-side memory, or background execution.

## Run locally

Serve the repository root with any static HTTP server, then open the served page in a modern browser. For example:

```bash
python -m http.server 8000
```

Open `http://localhost:8000`. A secure context (HTTPS or localhost) is required for some browser capabilities such as service workers and WebGPU.

## Scientific and product status

This is an early browser prototype, not a custom-trained foundation model, production service, always-on agent, or independently validated AI system. Model outputs can be inaccurate; verify important information.

## Intellectual property notice

Copyright (c) 2026 James Phillip Palomares. All rights reserved. No license is granted by this repository at this time. Third-party dependencies and model weights remain subject to their own licenses and terms.

## Private project boundary

Private CNFT/CAG research, unpublished white papers, proprietary generator implementation, and private operating-system code remain in their separate private repositories. Do not add confidential material or credentials here.
