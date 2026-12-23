# DohVoiceAssistant

> A privacy-first, offline voice assistant running entirely on Raspberry Pi 5 + Hailo-10H

**No cloud. No subscription. Designed for local voice processing.**

Started as a fun experiment ("I want Darth Vader to tell me my schedule"). Became a mission when I realized this technology could actually help people—like the father building accessible home automation for his visually impaired daughter.

---

## Start here

The [Python assistant](src/voice_assistant_pi.py) accepts a typed prompt and speaks the reply. The code also includes microphone input via `--voice`. End-to-end voice performance depends on your hardware and model files. The roadmap tracks validation on the target Pi.

| Stage | Default in the Python assistant |
|---|---|
| Speech recognition in voice mode | faster-whisper, base.en |
| Language model | qwen2:1.5b via local hailo-ollama |
| Speech synthesis | sherpa-onnx with a Piper voice on the Pi CPU |

## Hardware Requirements

| Component | Approx. Cost | Notes |
|-----------|--------------|-------|
| Raspberry Pi 5 (16GB) | ~£120 | 8GB may work, 16GB recommended |
| Hailo AI HAT+ (Hailo-10H) | ~£140 | AI accelerator for STT/LLM |
| ReSpeaker Lite | ~£36 | USB mic + speaker |
| **Total** | **~£300** | One-time cost, no subscription |

---

## Try a typed question on a configured Pi

This is a smoke test for an existing setup. See the [hardware notes](hardware/HARDWARE_SETUP.md) and [HailoRT version notes](docs/HAILORT-5.1.1-TO-5.2.0.md) first. From the repository root, check that you have a Python environment at `.venv` with the [dependencies](requirements.txt), working audio output, a running local hailo-ollama server on port 8000 with the model installed, and a compatible Joe voice directory at `~/tts-models/vits-piper-en_US-joe-medium` or `SHERPA_TTS_MODEL`.

```bash
.venv/bin/python3 src/voice_assistant_pi.py --tts sherpa --loop
```

Type “What is two plus two?” and check for a spoken answer. For a separate microphone test, use `--voice` with the speech recognition model installed and the intended input selected.

The [text demo wrapper](scripts/run_text_demo.sh) also sets CPU limits and attempts to unmute the default output at 90% volume. The command above bypasses that wrapper. The [Hailo example launcher](scripts/run_hailo_voice_assistant.sh) starts the upstream hailo-apps example, a separate application.

## What to measure

Earlier Piper experiments reported a real-time factor of 0.5–1.0 and CPU spikes of 80–100%. Treat those as historical observations. For a useful comparison, report the model, voice, hardware and audio setup, then time the first audible word separately from total synthesis time. See the [latency](src/benchmark_latency.py) and [TTS comparison](src/benchmark_tts_comparison.py) scripts.

## Roadmap

- [x] Text → LLM → Voice output
- [ ] Validate microphone input on ReSpeaker Lite
- [ ] Validate the full voice loop (speak → listen → respond)
- [ ] RAG / personal context (feed it your MD files)
- [ ] Wake word detection
- [ ] Voice-to-action (home automation)
- [ ] Character voices (Darth Vader, Homer Simpson)

---

## Why This Matters

**Privacy:** The default setup targets local inference. Download models before testing with networking disabled.

**Accessibility:** Voice assistants that actually work for people who need them.

**Affordability:** ~£300 one-time vs. subscription lock-in.

**Learning:** This is a learning-in-public project. Code, learnings, and mistakes—all shared.

---

## Contributing

This project is in early stages. Contributions welcome:

- Bug reports and fixes
- Documentation improvements
- TTS latency measurements across voices
- Hardware alternatives
- Accessibility use cases

---

## License

MIT License - see [LICENSE](LICENSE)

---

## Resources

- [Hailo Apps Repository](https://github.com/hailo-ai/hailo-apps)
- [Piper TTS Voices](https://huggingface.co/rhasspy/piper-voices)
- [Sherpa-ONNX](https://github.com/k2-fsa/sherpa-onnx)

---

## Author

Building in public. Learning out loud.

Connect: [LinkedIn](https://www.linkedin.com/in/rrlino/)

---

*"Sometimes the best projects start as jokes and end up mattering."*
