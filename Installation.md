# Installation

Download `Sonoscribe-macos-arm64.zip` from [Releases](https://github.com/gvndkrishna/sonoscribe/releases). Unzip, move `Sonoscribe.app` to `/Applications`, then open it.

If macOS blocks the first launch, right-click the app and choose **Open**.

Grant **Microphone** and **Accessibility** to Sonoscribe. If holding Fn never starts listening, set **System Settings → Keyboard → Press Globe key to** to **Do Nothing**.

The first launch downloads the Whisper model into `~/.cache/huggingface/hub`. Later launches reuse it.

Requires macOS 14+ on Apple Silicon.
