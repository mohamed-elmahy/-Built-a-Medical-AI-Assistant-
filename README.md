# 🏥 MedVision AI — Medical AI Assistant

A free, open-source medical AI assistant powered by **LLaVA** and **Hugging Face**, running entirely on **Google Colab** with a **Gradio** interface.

---

## ✨ Features

| Feature | Description |
|--------|-------------|
| 🔬 **Medical Image Analysis** | Upload X-rays, MRIs, CT scans, or skin images for detailed AI analysis |
| 🩺 **Symptom Checker** | Describe symptoms and get a structured clinical assessment |
| 💬 **Medical Chat** | Ask any medical question in a conversational interface |

---

## 🧠 Models Used

- **[LLaVA-NeXT Mistral 7B](https://huggingface.co/llava-hf/llava-v1.6-mistral-7b-hf)** — Vision-language model that understands both images and text
- **4-bit Quantization** via `BitsAndBytes` — Runs on a free T4 GPU

---

## 🛠️ Tech Stack

- 🤗 Hugging Face Transformers
- ⚡ BitsAndBytes (4-bit quantization)
- 🎨 Gradio (UI)
- ☁️ Google Colab (free GPU)

---

## 🚀 How to Run

### Option 1: Google Colab (Recommended — Free)

1. Open `Medical_AI_Assistant.ipynb` in Google Colab
2. Set runtime to **T4 GPU**: `Runtime → Change runtime type → T4 GPU`
3. Run all cells in order
4. Click the public Gradio link that appears

### Option 2: Local

```bash
git clone https://github.com/YOUR_USERNAME/medvision-ai
cd medvision-ai
pip install -r requirements.txt
jupyter notebook Medical_AI_Assistant.ipynb
```

> ⚠️ Local requires a GPU with at least **8GB VRAM**

---

## 📋 Analysis Output Format

When you upload a medical image, the AI returns a structured report:

```
## Visual Findings
Detailed description of what's observed in the image.

## Differential Diagnosis
1. Condition A — High likelihood
2. Condition B — Medium likelihood
3. Condition C — Low likelihood

## Severity Assessment
Score: X/10 — Explanation

## Recommended Next Steps
- Tests needed
- Specialist to consult
- Urgent actions if any
```

---

## ⚠️ Disclaimer

This tool is for **educational purposes only** and does not constitute medical advice.
Always consult a qualified healthcare professional for diagnosis and treatment.

---

## 📁 Project Structure

```
medvision-ai/
│
├── Medical_AI_Assistant.ipynb   # Main Colab notebook
├── requirements.txt             # Python dependencies
└── README.md                    # This file
```

---

## 🌟 If you found this useful, give it a ⭐ on GitHub!
