# Palomares AI — Browser Edition

A static browser-based AI assistant prototype. It runs an open-weight language model on the visitor's device through Transformers.js. It requires no paid inference API and no API key.

## Try it

After GitHub Pages is enabled for this repository, open the published site over HTTPS and select **Load my AI brain**. The browser downloads the model on first use; later visits may benefit from the browser cache.

## Model and runtime

- Model: `onnx-community/Qwen2.5-0.5B-Instruct`
- Runtime: Transformers.js 3.7.2
- WebGPU with q4 quantization is preferred; WebAssembly q8 is the fallback.
- The model and runtime are downloaded from Hugging Face and jsDelivr. The first download can be large.

## Privacy and limitations

- Prompts and chat history are held in page memory and are not sent to an inference API by this app.
- This is a browser prototype, not an always-on cloud agent. It has no built-in web search, GitHub write access, server-side memory, or background execution.
- Do not enter passwords, access tokens, or other secrets.
- Small open models can make mistakes. Verify important output.
- Device memory, browser support, and download speed affect performance.

## Safety

The assistant is instructed to distinguish evidence from hypotheses, avoid claiming actions it did not perform, and require human approval for consequential changes. This prototype cannot make changes to external accounts.

## License

No license is granted by this repository at this time. All rights remain with their respective owners.
