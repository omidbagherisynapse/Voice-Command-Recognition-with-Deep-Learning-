# Voice Command Recognition with Deep Learning 🎤🔊

A deep learning model built from scratch that recognizes **voice commands** using **STFT (Spectrogram)** and **CNN** architecture. Perfect for **smart home automation** —控制 lights, fans, or any device with your voice!

## 🔥 What Makes It Special?
- ✅ **Customizable** — You can change the dataset to your own voice commands
- ✅ **Deep Learning** — Uses STFT + CNN for high accuracy
- ✅ **7 Voice Commands Included** — Left, Right, Go, No, Yes, and more
- ✅ **Smart Home Ready** — Control lights, fans, appliances
- ✅ **User-Friendly** — Easy to retrain with your own commands

## 🗣️ Built-in Voice Commands
The model is trained on **7 commands**, each with multiple voice samples:
1. **Left** 👈
2. **Right** 👉
3. **Go** 🏃
4. **No** ❌
5. **Yes** ✅

## 🧠 How It Works
1. **Dataset:** Collect voice samples for each command (multiple speakers)
2. **Preprocessing:** Convert audio to **STFT spectrograms** (visual representation of sound)
3. **Model:** CNN learns patterns from spectrograms
4. **Prediction:** Recognizes which command was spoken
5. **Customizable:** Replace dataset with your own commands anytime!

## 🏠 Perfect for Smart Home Automation
Imagine saying:
- **"Left"** → Turn left light on
- **"Right"** → Turn right light on  
- **"Go"** → Open door
- **"No"** → Cancel action
- **"Yes"** → Confirm action
- **"[Your command]"** → Any custom action you want!



## 📊 Model Architecture
- **Input:** STFT spectrograms (time-frequency representation of audio)
- **CNN Layers:** Convolutional + Pooling layers
- **Output:** 7 classes (voice commands)
- **Accuracy:** High (tested on multiple speakers)

## 🎯 Why This Matters
- ✅ **Hands-free control** — Perfect for smart homes
- ✅ **Customizable** — Train for YOUR voice and commands
- ✅ **No internet needed** — Fully offline
- ✅ **Fast inference** — Real-time response


## 🔮 Future Improvements
- [ ] Add more commands
- [ ] Deploy on Raspberry Pi
- [ ] Add noise cancellation
- [ ] Wake word detection ("Hey Device")

## 📧 Contact
Built by Omid Bagheri — making voice control accessible for everyone!
