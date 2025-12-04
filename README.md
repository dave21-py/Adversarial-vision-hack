### Adversarial Attacks on Computer Vision

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-red)
![Status](https://img.shields.io/badge/Status-Complete-green)

#### Executive Summary
This project demonstrates the fragility of modern Deep Learning Computer Vision systems (specifically **ResNet-50**) against **Adversarial Attacks**. 

By exploiting the mathematical gradients of the model, I successfully engineered "poisoned" images that look identical to humans but are completely misclassified by the AI. This highlights a critical "White-Box" security vulnerability in autonomous systems (Self-Driving Cars, FaceID, Medical Imaging).

---

#### The Experiments

I conducted two attacks to compare "Brute Force" vs. "Stealth" methodologies.

##### Experiment 1: The "Brute Force" Attack (FGSM)
I used the **Fast Gradient Sign Method (FGSM)** with a high epsilon (`0.7`). This takes one massive step in the direction of the loss gradient.

*   **Result:** The AI was fooled, switching from **Panda** to **Hog**.
*   **Drawback:** The image quality was destroyed. The "noise" was clearly visible to the human eye.
*   **AI Confidence:** Low (~34%).

![FGSM Result](panda_noise_fgsm.png)
*(Note: Left is Original, Middle is Noise, Right is Adversarial Example)*

---

#### Experiment 2: The "Silent Killer" (Iterative FGSM / PGD)
I used an **Iterative Attack**. Instead of one big push, I applied **50 tiny nudges** (`epsilon=0.05`) to the pixel values, optimizing the noise to be as effective as possible while remaining invisible.

*   **Result:** The AI classified the image as a **Chihuahua**.
*   **Key Finding:** The AI was **100% Confident** in this wrong answer.
*   **Visual Analysis:** To the human eye, the image still looks exactly like a Giant Panda.

![Iterative Result](panda_silent_attack.png)
*(Note: Left is Original, Middle is Noise, Right is Adversarial Example)*
---

#### Results Comparison

| Feature | FGSM (Exp 1) | Iterative / Silent (Exp 2) |
| :--- | :--- | :--- |
| **Attack Type** | Single-Step (Brute Force) | Multi-Step (Optimization) |
| **Noise Level** | High (Visible Static) | Low (Invisible) |
| **Human Perception** | "Messy/Broken Image" | "Giant Panda" |
| **AI Perception** | "Wild Boar" (Low Confidence) | **"Chihuahua" (100% Confidence)** |

---

#### Why this works
Neural Networks do not "see" shapes like humans do. They view images as matrices of pixel intensity. 
1.  I calculated the **Gradient** (the derivative of the loss function with respect to the input pixels).
2.  This revealed the "weak spots" of the model—specific pixels that, if brightened or darkened slightly, drastically change the mathematical output.
3.  By manipulating these pixels, we effectively "hallucinate" features (like dog fur texture) into the math, even though the visual shape remains a Panda.

#### How to Run
1.  Clone the repository.
2.  Install dependencies: `pip install -r requirements.txt`
3.  Run the notebook `Sublimal_AI_Hack.ipynb`.
