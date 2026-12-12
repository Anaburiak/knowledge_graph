# knowledge_graph
```
knowledge-graph-recsys/
├── data/
│   ├── raw/            # сырые выгрузки с API (в .gitignore, кроме небольшого сэмпла)
│   ├── processed/      # очищенные датасеты для обучения и тестов
│   └── knowledge_graph.json
├── src/
│   ├── init.py
│   ├── data_loader.py  # парсинг и валидация данных с Codeforces API
│   ├── graph_utils.py  # работа с графом (NetworkX), проверка на ацикличность
│   └── models/         # папка для будущих ML-моделей
├── notebooks/          # EDA и прототипирование экспериментов
├── requirements.txt
└── README.md
```
