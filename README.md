#  Steganography Guardian Artificial Intelligence

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1MAStYXUMjXCUC9W85-r86Xq_rI6Dcdot?usp=sharing)

### *Combining Convolutional Neural Networks and Gemini 3 for Advanced Cyber-Defense*

---

##  Project Overview
**Steganography Guardian Artificial Intelligence** is a high-level cybersecurity tool developed for the **Gemini 3 Hackathon**. It addresses the critical challenge of "Invisible Data Exfiltration," where malicious actors hide commands or stolen data within innocent-looking digital images.

This project implements a dual-layer defense system:
1.  **Neural Detection Layer:** A custom-trained Convolutional Neural Network (CNN) that scans image pixels for statistical anomalies caused by Least Significant Bit (LSB) manipulation.
2.  **Cognitive Analysis Layer:** Integration with the **Gemini 3 API** to perform forensic analysis on extracted messages, determining the threat level and intent of the hidden communication.



---

##  How It Works
* **Image Processing:** Digital images are normalized and processed into bit-layers to expose the Least Significant Bit (LSB).
* **CNN Inference:** The deep learning model identifies if the image is "Clean" or "Suspect" by detecting patterns invisible to the human eye.
* **Data Extraction:** If a threat is detected, the hidden binary payload is reconstructed into a readable text message.
* **Intelligence Reporting:** The extracted message is sent to **Gemini 3**, which provides a detailed security briefing and recommended countermeasures.



---

##  Technical Specifications
* **Deep Learning Framework:** TensorFlow / Keras.
* **Architecture:** Multi-layer CNN with Max-Pooling and Dropout for robust feature extraction.
* **Intelligence Engine:** Google Gemini 3 Flash (via Google Generative AI SDK).
* **Target:** Detection of encrypted or randomized LSB steganography.

---

##  Performance
The model is optimized to distinguish between natural image noise and artificial steganographic noise, achieving high accuracy in detecting hidden payloads that bypass traditional signature-based firewalls.



---

##  Why Steganography Guardian?
Traditional security tools often miss steganographic payloads because the file remains a valid, viewable image. Our solution provides a proactive shield, ensuring that "hidden in plain sight" is no longer a viable option for cyber-criminals.

---

### 👤 Author
* **Boulali djennat** - Participant in the Gemini 3 Hackathon 2026.
