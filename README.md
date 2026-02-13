# Лабораторные работы по машинному обучению

Данный репозиторий содержит цикл лабораторных работ, выполненных в рамках курса 
«Машинное обучение» (СПбГЭТУ «ЛЭТИ»).

## Структура репозитория

| Папка | Описание |
|-------|----------|
| [`lab1_classification/`](./lab1_classification) | **Классификация** — KNN, SVM, Random Forest. Прогнозирование задержек доставки FedEx. |
| [`lab2_clustering/`](./lab2_clustering) | **Кластеризация** — K-Means, DBSCAN, иерархическая кластеризация. |
| [`lab3_regression/`](./lab3_regression) | **Регрессия** — Linear, Lasso, Ridge. |

## Стек технологий

- Python 3.8+
- pandas, numpy, scikit-learn
- matplotlib, seaborn
- Jupyter Notebook

## Запуск

```bash
# 1. Клонировать репозиторий
git clone https://github.com/yourusername/ml-labs.git
cd ml-labs

# 2. Создать виртуальное окружение
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
# .venv\Scripts\activate   # Windows

# 3. Установить зависимости
pip install -r requirements.txt

# 4. Запустить любую лабу
jupyter notebook lab1_classification/lab1_knn_svm_rf.ipynb