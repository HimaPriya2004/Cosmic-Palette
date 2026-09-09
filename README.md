# 🌌 Cosmic Palette

## Discovering Astronomical Color Patterns with Unsupervised Machine Learning

Cosmic Palette is a small machine learning experiment exploring whether unsupervised learning can identify meaningful patterns in the photometric colors of astronomical objects.

The project uses real Sloan Digital Sky Survey (SDSS) photometric data and K-Means clustering to group objects based on their color profiles.

---

## 🎯 Project Question

Can machine learning discover distinct patterns in astronomical photometric color space?

---

## 📊 Dataset

The project uses a sample of 500 astronomical objects from SDSS photometric data.

The dataset contains measurements in five photometric bands:

- u
- g
- r
- i
- z

From these measurements, four color indices were created:

- u-g
- g-r
- r-i
- i-z

---

## 🤖 Machine Learning Approach

The project follows these steps:

1. Load SDSS photometric data
2. Engineer astronomical color features
3. Standardize the features using `StandardScaler`
4. Apply K-Means clustering
5. Test different cluster counts
6. Evaluate clustering using silhouette score
7. Analyze the resulting cluster profiles
8. Visualize the discovered groups

---

## 🔬 Model Selection

Four cluster configurations were tested:

| Number of Clusters | Silhouette Score |
|---|---:|
| K = 2 | **0.314** |
| K = 3 | 0.235 |
| K = 4 | 0.239 |
| K = 5 | 0.248 |

K = 2 produced the highest silhouette score among the tested configurations.

---

## 🌌 Results

The final K-Means model identified two photometric color-pattern groups:

| Cluster | u-g | g-r | r-i | i-z | Objects |
|---|---:|---:|---:|---:|---:|
| Cluster 0 | 0.44 | 1.43 | 1.25 | 0.63 | 210 |
| Cluster 1 | 1.61 | 0.92 | 0.46 | 0.15 | 290 |

The groups show noticeably different multi-dimensional photometric color profiles, although some overlap remains.

### Final Visualization

![Cosmic Palette Clusters](cosmic_palette.png)

---

## 🛠️ Technologies

- Python
- Pandas
- Scikit-learn
- Matplotlib
- K-Means Clustering
- StandardScaler
- Silhouette Score
- Google Colab

---

## 💡 Key Learning

This project provided hands-on experience with unsupervised machine learning, feature engineering, model selection, clustering evaluation, and data visualization.

A key lesson was that clustering results should be evaluated rather than simply accepted. Different values of K were tested and compared using silhouette scores.

---

## ⚠️ Limitations

This is an exploratory machine learning experiment rather than a scientific classification system.

The clusters should not automatically be interpreted as specific astronomical object types because the model was trained without ground-truth astronomical classifications.

The analysis also uses a relatively small sample of 500 objects and only four derived photometric color features.

---

## 🚀 Future Improvements

Possible extensions include:

- Using a larger SDSS dataset
- Comparing K-Means with other clustering algorithms
- Including additional photometric features
- Comparing clusters against known astronomical classifications
- Exploring dimensionality reduction techniques such as PCA
