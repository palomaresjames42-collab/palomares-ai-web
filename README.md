# Palomares AI — Public Browser Preview

This repository contains only the public browser interface for Palomares AI. It does not contain private CNFT/CAG research, proprietary generator designs, private operating-system code, credentials, or server-side agent infrastructure.

## Try it
After GitHub Pages is enabled for this repository, open the published site over HTTPS and select **Load my AI brain**. The browser downloads the open-weight model on first use and may cache it for later sessions.

## Model and runtime
- Model: `onnx-community/Qwen2.5-0.5B-Instruct`
- Runtime: Transformers.js 3.7.2
- WebGPU with q4 quantization is preferred; WebAssembly q8 is the fallback.
- Model/runtime files are downloaded from Hugging Face and jsDelivr. Initial download can be substantial.

## Privacy and limitations
- Prompts and chat history are held in page memory; the app does not send them to an inference API.
- This is a browser prototype, not a custom-trained model, always-on agent, or server.
- It has no built-in web search, GitHub write access, server-side memory, or background execution.
- Do not enter passwords, access tokens, or other secrets.
- Small open models can make mistakes. Verify important output.
- Device memory, browser support, and download speed affect performance.

## Intellectual property notice
Copyright (c) 2026 James Phillip Palomares. All rights reserved. No license is granted by this repository at this time. Third-party dependencies and model weights remain subject to their own licenses and terms.

## Private project boundary
Private CNFT/CAG research, unpublished white papers, proprietary generator implementation, and private operating-system code remain in their separate private repositories. Do not add confidential material or credentials here.
