
# 🖼️ Neural Style Transfer

This project implements **Neural Style Transfer (NST)** using **Adaptive Instance Normalization (AdaIN)**.  
The encoder is based on **VGG**, and the decoder reconstructs the stylized image.

---

## 🚀 Features
- Upload a **content image** and a **style image**.
- Generates a new image that preserves the **content** of the first image while adopting the **style** of the second.
- Uses **AdaIN** for flexible style transfer.
- Encoder: **VGG** network pretrained on ImageNet.

---

## 📂 How It Works
1. **Content image** → passed through VGG encoder.
2. **Style image** → also passed through VGG encoder.
3. **AdaIN** aligns the statistics (mean & variance) of content features to style features.
4. **Decoder** reconstructs the stylized image.

---

## Glimpses from app

<img width="1916" height="918" alt="Screenshot 2026-05-25 061309" src="https://github.com/user-attachments/assets/e79ae779-3484-4df5-b4e7-80b1085b59d1" />


<img width="1918" height="920" alt="Screenshot 2026-05-25 061324" src="https://github.com/user-attachments/assets/65c3861a-f914-44ae-bb96-4a36e6c1f2da" />


<img width="1919" height="899" alt="Screenshot 2026-05-25 081623" src="https://github.com/user-attachments/assets/2707558a-d6c4-4d97-86f9-7b5411c77608" />

<img width="1919" height="864" alt="Screenshot 2026-05-25 081637" src="https://github.com/user-attachments/assets/4bc45d13-14cb-4f7a-87ad-f8a87c78773a" />
