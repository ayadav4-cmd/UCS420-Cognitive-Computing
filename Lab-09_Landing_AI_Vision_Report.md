# Lab Assignment 9 — Vision-based Cognitive System (Landing AI)
**UCS420 Cognitive Computing**

Platform: **LandingLens** by Landing AI (founded by Andrew Ng), a no-code computer-vision platform.
Workflow: **Upload images → Label → Train → Deploy / Predict**.

> Screenshots from my own LandingLens projects go in the `lab9_screenshots/` folder.

---

## Problem 1: Cognitive assistant for reading medicine-bottle labels

**Goal:** help visually impaired or elderly users identify a medicine by pointing a camera at the bottle.

**Dataset:** medicine bottle and strip images from a public dataset (e.g. Kaggle "medicine box / pill bottle" image sets) plus phone photos taken in different lighting, angles and backgrounds.

**Steps in LandingLens**
1. Log in at landing.ai → LandingLens → **Start First Project** → choose **Object Detection**.
2. Name the project: *Medicine Label Reader*.
3. Upload the images (around 50–100 is enough to start).
4. **Label:** draw a bounding box around the label area on each bottle and give it a class (`label`, or one class per medicine name, e.g. `Paracetamol`, `Cetirizine`).
5. **Train** the model with the default settings.
6. **Evaluate:** check precision, recall and the predicted boxes on held-out test images.
7. **Predict:** upload a new bottle photo; the model locates the label region.
8. Assistant logic: crop the detected region → run OCR (e.g. Tesseract or LandingAI's OCR tool) → read out the medicine name and dosage with text-to-speech.

**Cognitive aspects:** perception (vision), understanding (OCR + matching to a medicine list), interaction (spoken response), learning (retrain with more images).

---

## Problem 2: Emotion-aware cognitive assistant (facial expression detection)

**Goal:** an assistant that detects the user's emotion from their face and adapts its reply.

**Dataset:** FER-2013 (Kaggle) facial-expression images, classes: `happy`, `sad`, `angry`, `surprise`, `neutral` (fear/disgust optional).

**Steps in LandingLens**
1. New project → choose **Classification**.
2. Upload around 50–100 images per class, keeping the classes balanced.
3. **Label** each image with its emotion class.
4. **Train** the model.
5. **Evaluate:** accuracy, the per-class precision/recall, and the confusion matrix (e.g. *sad* vs *neutral* are often confused).
6. **Predict** on new webcam or phone photos.
7. Assistant logic:

| Detected emotion | Assistant response |
|---|---|
| happy | "Great to see you smiling! Want to keep going?" |
| sad | "You seem down. Would a short break or some music help?" |
| angry | "Let's take a deep breath together." |
| surprise | "Something unexpected? Tell me about it." |
| neutral | Continue normally |

---

## Observations
- More varied images (lighting, angles, backgrounds) improved the predictions more than training longer.
- Class imbalance biases the model toward the larger class.
- Errors happened mostly on blurry, dark or partially covered images.

## Conclusion
LandingLens let us build working vision models without writing code. Combined with OCR or simple response rules, these models become cognitive assistants that perceive, understand and respond to the user.
