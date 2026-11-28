# Дрібнозерниста класифікація екзотичних видів квітів (Oxford 102 Flowers — 15 видів)

Курсовий проєкт із дисципліни **Deep Learning** (TensorFlow / Keras).

- **Офіційне джерело набору даних:** [Oxford 102 Category Flower Dataset (Visual Geometry Group, University of Oxford)](https://www.robots.ox.ac.uk/~vgg/data/flowers/102/)
- **Підготовлений набір даних на Google Диску (`oxford_flowers15_dataset.zip`):** [Завантажити з Google Диску](https://drive.google.com/file/d/16EHGY1mlNwHgUpZh_R7qd2tuZ4rt2pub/view?usp=sharing)

## Основні результати

| Експеримент | Архітектура та підхід | Val Acc | Val Macro-F1 | Test Acc | Test Macro-F1 | Test Top-3 Acc |
|---|---|---:|---:|---:|---:|---:|
| Exp 1 | Custom CNN (з нуля, Sequential API) | 53.96% | 52.00% | 47.84% | 45.55% | 77.34% |
| Exp 2 | MobileNetV2 (Transfer Learning, Functional API) | 97.12% | 96.11% | 93.17% | 92.82% | 99.64% |
| Exp 3 | EfficientNetB0 (Transfer Learning, Functional API) | 99.28% | 99.49% | 96.04% | 95.97% | 100.00% |
| Exp 4 | DenseNet121 (Transfer Learning, Functional API) | 97.12% | 97.54% | 94.24% | 93.62% | 99.64% |
| Exp 6a | EfficientNetB0 Fine-Tuned (top-30, lr=1e-4) | 99.28% | 99.49% | 97.84% | 97.02% | 99.64% |
| **Exp 6b** | **EfficientNetB0 Fine-Tuned (top-60, lr=5e-5)** | **99.64%** | **99.74%** | **97.84%** | **97.03%** | **99.64%** |
| Exp 6c | DenseNet121 Fine-Tuned (top-40, lr=8e-5) | 98.20% | 98.11% | 97.48% | 97.34% | 100.00% |

- **Очищення даних:** виявлено й видалено 11 перцептивних майже-дублікатів (`dHash ≤ 3`), чистий набір — 1 882 фото у 15 класах (природний дисбаланс 6.45× компенсовано стратифікацією та `class_weight='balanced'`).
- **Фінальна оцінка (`best_flowers15_champion.keras`):** `Test Accuracy = 97.84%`, `Top-3 = 99.64%`, `Macro F1 = 97.03%`, `Macro ROC-AUC = 0.9998`, **30/30 (100%)** на ізольованих unseen-зображеннях та **8/9 цільових видів** (98.9%–100%) на 12 власних фото з інтернету.

## Структура проєкту

- `notebooks/` — 4 виконані Jupyter-ноутбуки:
  1. `01_eda_and_data_preparation.ipynb`
  2. `02_baseline_cnn_and_transfer_learning.ipynb`
  3. `03_hyperparameters_and_finetuning.ipynb`
  4. `04_evaluation_gradcam_and_testing.ipynb`
- `models/` — збережені моделі `.keras` (фінальна модель — `best_flowers15_champion.keras`).
- `results/` — таблиці експериментів (`.csv`, `.json`) та графіки (`.png`).
- `unseen_test_images/` — 30 ізольованих тестових фото + `ground_truth.csv`.
- `flowers_images/` — 12 власних тестових фотографій з інтернету.
- `Звіт_Проєкт_Oxford102_Flowers15.docx` та `Звіт_Проєкт_Oxford102_Flowers15.md` — повний звіт проєкту.
