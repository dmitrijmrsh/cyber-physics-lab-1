# cyber-physics-lab-1

## Запуск

### 1. Создать виртуальное окружение и установить зависимости

```bash
python -m venv .venv
source .venv/bin/activate        # Linux / macOS
# .venv\Scripts\activate         # Windows

pip install -r requirements.txt
```

### 2. Запустить ноутбук

```bash
jupyter notebook main.ipynb
```

Или открыть `main.ipynb` в VS Code / JupyterLab и запустить все ячейки.

---

## Результаты

Датасет: [Apple Tree Leaf Disease Dataset](https://www.kaggle.com/datasets/nirmalsankalana/apple-tree-leaf-disease-dataset) (5 классов: Alternaria leaf spot, Brown spot, Gray spot, Healthy leaf, Rust).

Метрики измерялись на валидационной выборке (20%) по лучшей эпохе из 5.

| Модель                      | Accuracy | Macro F1-score |
|-----------------------------|----------|----------------|
| ResNet18                    | 0.8797   | 0.8803         |
| ResNet18 + Augmentations    | 0.9461   | 0.9383         |
| ViT (vit_b_16)              | 0.9876   | 0.9865         |
| ViT + Augmentations         | 0.9876   | 0.9879         |
| Custom CNN                  | 0.9129   | 0.9150         |
| Custom CNN + Augmentations  | 0.9087   | 0.9051         |
| Custom ViT                  | 0.3402   | 0.1015         |
| Custom ViT + Augmentations  | 0.3402   | 0.1015         |