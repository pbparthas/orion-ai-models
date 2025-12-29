# Orion AI Models

**AI model files for [Orion](https://github.com/pbparthas/Orion) - AI-Powered Notification Intelligence**

This repository hosts the pre-trained language models used by Orion for local, on-device notification classification and intelligence.

---

## 📦 Available Models

### Gemma 2B IT GPU INT4
- **Version**: v1.0-gemma
- **Size**: 1.5 GB
- **Format**: MediaPipe TFLite (GPU-optimized)
- **Accuracy**: 70-75% (classification tasks)
- **Framework**: Google MediaPipe GenAI
- **Use Case**: Default model for mid-range devices (4-6 GB RAM)
- **License**: Gemma Terms of Use (Google)

**Download**: See [Releases](https://github.com/pbparthas/orion-ai-models/releases)

### Mistral 7B Instruct v0.2 MLC (Coming Soon)
- **Version**: v1.0-mistral (Week 3)
- **Size**: 4.1 GB
- **Format**: MLC-LLM (GPU-accelerated)
- **Accuracy**: 80-85% (classification tasks)
- **Framework**: MLC LLM Engine
- **Use Case**: Premium model for high-end devices (8+ GB RAM)
- **License**: Apache 2.0

---

## 🚀 Usage

These models are automatically downloaded by the Orion app during onboarding or when selected in Settings.

**No manual download required** - The app handles everything:
1. User selects AI model in Orion
2. App downloads from this repo (WiFi recommended)
3. Model cached in app's internal storage
4. All inference runs 100% on-device (privacy-first)

---

## 🔒 Privacy & Security

**All models run completely offline:**
- ✅ Data never leaves your device
- ✅ No internet required after download
- ✅ No analytics, no telemetry
- ✅ 100% private notification processing

---

## 📊 Model Comparison

| Model | Size | RAM Required | Accuracy | Speed | Use Case |
|-------|------|--------------|----------|-------|----------|
| **Gemma 2B** | 1.5 GB | 4-6 GB | 70-75% | Fast (50-100 tok/s) | Default, battery-friendly |
| **Mistral 7B** | 4.1 GB | 8+ GB | 80-85% | Moderate (15-30 tok/s) | Premium, high accuracy |

---

## 🏗️ Technical Details

**Gemma 2B**:
- Source: [Google Gemma on Kaggle](https://www.kaggle.com/models/google/gemma/tfLite/gemma-2b-it-gpu-int4)
- Quantization: INT4 (4-bit)
- Optimized for: Mobile GPU (Adreno, Mali)
- Context window: 1024 tokens

**Mistral 7B MLC**:
- Source: [MLC AI on HuggingFace](https://huggingface.co/mlc-ai/Mistral-7B-Instruct-v0.2-q4f16_1-MLC)
- Quantization: Q4F16_1 (mixed 4/16-bit)
- Optimized for: Mobile GPU via TVM/Vulkan
- Context window: 4096 tokens

---

## 📝 License

**Repository**: MIT License (hosting infrastructure)

**Models**:
- Gemma 2B: Subject to [Gemma Terms of Use](https://ai.google.dev/gemma/terms)
- Mistral 7B: Apache 2.0 License

**Important**: By downloading these models, you agree to their respective licenses.

---

## 🔗 Links

- **Orion App**: https://github.com/pbparthas/Orion
- **Report Issues**: https://github.com/pbparthas/Orion/issues
- **Model Updates**: Check releases for new versions

---

## ⚙️ For Developers

**Integrating into your own app:**

```kotlin
// Download URL format
val gemmaUrl = "https://github.com/pbparthas/orion-ai-models/releases/download/v1.0-gemma/gemma-2b-it-gpu-int4.bin"
val mistralUrl = "https://github.com/pbparthas/orion-ai-models/releases/download/v1.0-mistral/mistral-7b-mlc.tar.gz"

// Download to internal storage
// Extract if needed (for Mistral)
// Load with MediaPipe (Gemma) or MLC LLM (Mistral)
```

---

**Built with ❤️ for privacy-first AI on Android**
