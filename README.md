English
-------
This project trains and evaluates multiclass logistic regression models to classify cyber-attack types using the dataset in [7-cyber_attack_data.csv](7-cyber_attack_data.csv). The main experiment is implemented in the notebook [7-multiclass logistic regression.ipynb](7-multiclass logistic regression.ipynb).

Quick overview
- Load dataset with: `df = pd.read_csv('7-cyber_attack_data.csv')` (see [`df`](7-multiclass logistic regression.ipynb))
- Features are stored in [`X`](7-multiclass logistic regression.ipynb) and label in [`y`](7-multiclass logistic regression.ipynb).
- Train/test split: [`X_train`, `X_test`, `y_train`, `y_test`](7-multiclass logistic regression.ipynb) via [`train_test_split`](7-multiclass logistic regression.ipynb).
- Models:
  - Baseline: [`LogisticRegression()`](7-multiclass logistic regression.ipynb) → [`model`](7-multiclass logistic regression.ipynb)
  - One-vs-One: [`OneVsOneClassifier`](7-multiclass logistic regression.ipynb) → [`onevsonemodel`](7-multiclass logistic regression.ipynb)
  - One-vs-Rest: [`OneVsRestClassifier`](7-multiclass logistic regression.ipynb) → [`onerestmodel`](7-multiclass logistic regression.ipynb)
- Evaluation metrics: [`accuracy_score`](7-multiclass logistic regression.ipynb), [`classification_report`](7-multiclass logistic regression.ipynb), [`confusion_matrix`](7-multiclass logistic regression.ipynb).

Run instructions
1. Install dependencies:
   ```
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```
2. Open and run the notebook: [7-multiclass logistic regression.ipynb](7-multiclass logistic regression.ipynb).
3. The notebook loads data from [7-cyber_attack_data.csv](7-cyber_attack_data.csv), trains models, and prints metrics.

Notes
- The dataset contains 10 float features and an integer `attack_type` label. (See `df.info()` in the notebook.)
- Adjust `random_state` or `test_size` in [`train_test_split`](7-multiclass logistic regression.ipynb) to reproduce different splits.

Türkçe
-------
Bu proje, [7-cyber_attack_data.csv](7-cyber_attack_data.csv) veri setini kullanarak çok sınıflı (multiclass) lojistik regresyon modelleri ile siber saldırı türlerini sınıflandırmayı hedefler. Deneyler ve kodlar ana notebookta: [7-multiclass logistic regression.ipynb](7-multiclass logistic regression.ipynb).

Kısa açıklama
- Veri yükleme: `df = pd.read_csv('7-cyber_attack_data.csv')` (bkz. [`df`](7-multiclass logistic regression.ipynb))
- Özellikler: [`X`](7-multiclass logistic regression.ipynb), hedef etiket: [`y`](7-multiclass logistic regression.ipynb).
- Eğitim/test bölmesi: [`X_train`, `X_test`, `y_train`, `y_test`](7-multiclass logistic regression.ipynb) — [`train_test_split`](7-multiclass logistic regression.ipynb).
- Modeller:
  - Temel: [`LogisticRegression()`](7-multiclass logistic regression.ipynb) → [`model`](7-multiclass logistic regression.ipynb)
  - One-vs-One: [`OneVsOneClassifier`](7-multiclass logistic regression.ipynb) → [`onevsonemodel`](7-multiclass logistic regression.ipynb)
  - One-vs-Rest: [`OneVsRestClassifier`](7-multiclass logistic regression.ipynb) → [`onerestmodel`](7-multiclass logistic regression.ipynb)
- Değerlendirme: [`accuracy_score`](7-multiclass logistic regression.ipynb), [`classification_report`](7-multiclass logistic regression.ipynb), [`confusion_matrix`](7-multiclass logistic regression.ipynb).

Çalıştırma
1. Bağımlılıkları kurun:
   ```
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```
2. Notebook'u açıp çalıştırın: [7-multiclass logistic regression.ipynb](7-multiclass logistic regression.ipynb).
3. Notebook, veriyi [7-cyber_attack_data.csv](7-cyber_attack_data.csv) dosyasından yükler, modelleri eğitir ve metrikleri yazdırır.

Notlar
- Veri seti 10 adet float özellik ve bir `attack_type` int etiketi içerir (notebook'ta `df.info()`).
- Farklı veri bölmeleri için [`train_test_split`](7-multiclass logistic regression.ipynb) parametrelerini (`random_state`, `test_size`) değiştirin.
