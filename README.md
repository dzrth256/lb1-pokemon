
<p align="center">
  <img src="assets/header.png" alt="Лабораторна робота №1" width="100%"/>
</p>

<p align="center">
  <img src="assets/python_icon.png" alt="Python" height="50"/>
  <img src="assets/pandas_icon.png" alt="Pandas" height="50"/>
  <img src="assets/jupyter_icon.png" alt="Jupyter" height="50"/>
</p>

<p align="center">
  <b>
    <a href="report.ipynb">Звіт з роботи</a>
    &nbsp;·&nbsp;
    <a href="data/pokemon_clean.csv">Очищені покемони</a>
    &nbsp;·&nbsp;
    <a href="data/combats_unique.csv">Унікальні бої</a>
  </b>
</p>

---

### Структура репозиторію

```text
lb1-pokemon/
├── assets/
├── data/
│   ├── pokemon.csv
│   ├── combats.csv
│   ├── tests.csv
│   ├── type_chart.csv
│   ├── pokemon_clean.csv
│   └── combats_unique.csv
├── report.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

### Запуск

```bash
python -m pip install -r requirements.txt
python -m notebook report.ipynb
```
