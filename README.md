# Palomares AI — Public Browser Preview

This repository contains only the public browser interface for Palomares AI. It does not contain private CNFT/CAG research, proprietary generator designs, private operating-system code, credentials, or server-side agent infrastructure.

## Try it
After GitHub Pages is enabled for this repository, open the published site over HTTPS and select **Load my AI brain**. The browser downloads the open-weight model on first use and may cache some files for later sessions.

## Model and runtime
- Model: `onnx-community/Qwen2.5-0.5B-Instruct`
- Runtime: Transformers.js 3.7.2
- WebGPU with q4 quantization is preferred; WebAssembly q8 is the fallback.
- Model/runtime files are downloaded from Hugging Face and jsDelivr. Initial download can be substantial.

## Offline behavior
- The service worker caches the same-origin application shell so the interface can reopen after a successful first visit.
- The model and Transformers.js runtime are fetched from external origins and are not guaranteed to be available offline.
- Offline inference is possible only if the browser already has every required model and runtime asset cached. This is not guaranteed by the app.
- A first-time visit and model download require an internet connection.

## Privacy and limitations
- Prompts are passed to the local in-browser model; the app does not send prompt content to an inference API.
- Chat history is persisted in this browser profile's local storage on this device. It is not synced by this app to another device. Use **Clear memory** to remove the saved history, or **Export chat** to download a copy.
- Browser storage is not an encrypted vault. Avoid entering passwords, access tokens, financial details, private research, or other sensitive information, especially on shared devices.
- The browser must still contact Hugging Face/jsDelivr to download model/runtime files; those requests disclose ordinary connection metadata to those providers.
- This is a browser prototype, not a custom-trained model, always-on agent, or server.
- It has no built-in web search, GitHub write access, server-side memory, or background execution.
- Small open models can make mistakes. Verify important output.
- Device memory, browser support, and download speed affect performance.

## Intellectual property notice
Copyright (c) 2026 James Phillip Palomares. All rights reserved. No license is granted by this repository at this time. Third-party dependencies and model weights remain subject to their own licenses and terms.

## Private project boundary
Private CNFT/CAG research, unpublished white papers, proprietary generator implementation, and private operating-system code remain in their separate private repositories. Do not add confidential material or credentials here.
