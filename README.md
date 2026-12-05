# Shahriar M. Sakib

**Machine learning researcher · M.S. Robotics (AI & Perception), UC Riverside**

[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-4285F4?style=flat&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?hl=en&user=uhqo-rcAAAAJ)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shahriarmsakib/)
[![Email](https://img.shields.io/badge/ssaki004%40ucr.edu-555555?style=flat&logo=maildotru&logoColor=white)](mailto:ssaki004@ucr.edu)
![Location](https://img.shields.io/badge/Riverside%2C%20CA-555555?style=flat&logo=googlemaps&logoColor=white)

I work on **reliable machine learning for real-world sensing**: how models behave when the signal is noisy, incomplete, or shifted from the data they were trained on, and how to build systems that hold up anyway. My work so far spans EMG-based hand-pose estimation, medical image analysis, and hydrological time-series forecasting, using robustness evaluation, transfer learning, and self-supervised learning.

I received my M.S. in Robotics (AI & Perception) from UC Riverside, where I was a student researcher and teaching assistant. I currently work as a Research Data Analyst at the California Employment Development Department, building statistical and ML pipelines over administrative datasets with more than 5 million records. Before that, I studied Electrical & Electronic Engineering at the Military Institute of Science and Technology, Dhaka.

**Research interests:** robust and reliable ML · robot learning and perception · multimodal and representation learning · ML for scientific and biomedical data

---

### News

- **Jul 2025** — Our paper on transfer-learning LSTMs for basin-wide groundwater forecasting is out in *Hydrological Sciences Journal*.
- **Aug 2024** — Joined the California Employment Development Department as a Research Data Analyst II.
- **Jan 2024** — Our paper on lightweight breast-cancer histopathology classification is out in *Heliyon*.
- **Dec 2023** — Completed my M.S. in Robotics (AI & Perception) at UC Riverside.

---

### Publications

<table>

<tr>
<td width="34%" valign="top"><img src="assets/hsj2025.jpg" width="100%" alt="TL-LSTM architecture"></td>
<td valign="top">
<b>Basin-wide groundwater level forecasting in Kumamoto, Japan: integrating transfer learning with Long Short-Term Memory network</b><br>
A. T. M. S. Rahman, <b>S. M. Sakib</b>, M. K. Reza, A. Basak, K. N. Hafiz, M. S. Islam, T. Hosono<br>
<i>Hydrological Sciences Journal</i>, 70(14), 2590–2608, 2025<br>
<a href="https://doi.org/10.1080/02626667.2025.2530120">Paper</a> ·
<a href="https://github.com/Shahriarmsakib/LSTM-based-Time-Series-Forecasting-for-ground-water-Level">Code</a><br>
<sub>Instead of training one LSTM per observation well, we pre-train a single model on the basin-average series and fine-tune its last layers for each well. The transferred models come close to per-well accuracy at a fraction of the development cost.</sub>
</td>
</tr>

<tr>
<td width="34%" valign="top"><img src="assets/heliyon2024.jpg" width="100%" alt="Shallow ResNet50 + Naive Inception architecture"></td>
<td valign="top">
<b>Enhancing breast cancer classification via histopathological image analysis: Leveraging self-supervised contrastive learning and transfer learning</b><br>
F. B. Ashraf, S. M. M. Alam, <b>S. M. Sakib</b><br>
<i>Heliyon</i>, 10(2), e24094, 2024<br>
<a href="https://doi.org/10.1016/j.heliyon.2024.e24094">Paper</a> ·
<a href="https://github.com/Shahriarmsakib/Histopathological-image-classification-for-Breast-Cancer">Code</a><br>
<sub>A 3.6M-parameter hybrid of a truncated ResNet50 and a naive Inception block reaches 98% accuracy at 40X and 200X on BreakHis. The best prior models in our comparison used about 8M parameters or more.</sub>
</td>
</tr>

</table>

---

### Selected projects

| Project | What it does | Stack |
|---|---|---|
| [EMG-Robust](https://github.com/Shahriarmsakib/emg-robust-toolkit) | Stress-testing toolkit for surface-EMG hand-pose models: injects controlled noise, channel dropout, amplitude loss and timing shift, and reports how much each model's 3D hand-landmark error grows. *Accepted at HRI 2027* ([preprint](https://doi.org/10.5281/zenodo.24812118)). | PyTorch |
| [Facial expression recognition](https://github.com/Shahriarmsakib/Facial-Expression-Recognition-using-CNN) | Seven-class emotion recognition on FER2013 (custom CNN vs. VGG16, with and without augmentation), deployed as a real-time webcam demo | TensorFlow/Keras, OpenCV |
| [Room occupancy estimation](https://github.com/Shahriarmsakib/Room-Occupancy-Estimation) | Occupancy prediction from a multi-sensor (light, sound, CO₂, temperature, motion) dataset with heavy class imbalance; compares classical models and data representations | scikit-learn, Keras |
| [Airbrush: real-time air drawing](https://github.com/Shahriarmsakib/Virtual-canvas) | Touchless drawing from a webcam: tracks a colored fingertip marker (HSV thresholding, morphology, contour centroid) and paints on a virtual canvas with an on-screen palette | OpenCV |
| [Anime recommender](https://github.com/Shahriarmsakib/Recommender-System-for-Anime-Recommendations) | Embedding-based collaborative filtering for similar-item, similar-user, and personalized recommendations | TensorFlow/Keras |

<details>
<summary><b>Implementations from scratch (graduate coursework)</b></summary>
<br>

| Repository | Topic |
|---|---|
| [Gaussian-Mixture-Model-Estimation-using-EM](https://github.com/Shahriarmsakib/Gaussian-Mixture-Model-Estimation-using-EM) | EM for Gaussian mixtures, including model misspecification |
| [Principal-Component-Analysis-PCA-on-MNIST-Dataset-](https://github.com/Shahriarmsakib/Principal-Component-Analysis-PCA-on-MNIST-Dataset-) | PCA by eigendecomposition; reconstruction error vs. retained components |
| [Linear-regression-and-logistic-regression](https://github.com/Shahriarmsakib/Linear-regression-and-logistic-regression) | Closed-form and gradient-descent regression; logistic regression from scratch |
| [-Deep-Convolutional-Neural-Network-CNN-feature-extraction-using-Pytorch](https://github.com/Shahriarmsakib/-Deep-Convolutional-Neural-Network-CNN-feature-extraction-using-Pytorch) | ResNet-50 features → multinomial logistic regression → hand-written ROC |
| [Feature-Selection-with-Nearest-Neighbor](https://github.com/Shahriarmsakib/Feature-Selection-with-Nearest-Neighbor) | Forward selection / backward elimination wrapped around k-NN |
| [8-Puzzle-problem-](https://github.com/Shahriarmsakib/8-Puzzle-problem-) | Uniform-cost search and A* (misplaced-tile, Manhattan) |
| [spam-detection-model-using-Bayesian-modeling-NLP](https://github.com/Shahriarmsakib/spam-detection-model-using-Bayesian-modeling-NLP) | TF-IDF + Naive Bayes SMS spam filtering |

</details>

---

### Tools

**ML:** PyTorch · TensorFlow/Keras · scikit-learn<br>
**Data & scientific computing:** Python · SQL · NumPy · pandas · SciPy · MATLAB · C<br>
**Robotics & vision:** ROS · OpenCV

<sub>Elsewhere: [Google Scholar](https://scholar.google.com/citations?hl=en&user=uhqo-rcAAAAJ) · [LinkedIn](https://www.linkedin.com/in/shahriarmsakib/)</sub>
