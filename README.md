# Анализ тональности текста — лабораторные работы

Шулегин А.А., гр. 1307, СПбГЭТУ «ЛЭТИ». Преподаватель: Малютин Е.В.

| № | Тема | Папка | Colab |
|---|---|---|---|
| 1 | Извлечение знаний из текста и граф знаний (Natasha, правила, NetworkX) | [lab1-knowledge-graph](lab1-knowledge-graph) | [открыть](https://colab.research.google.com/drive/1s11gfyxIE3imSlgUs15OLNOjc9sDR2-C) |
| 2 | Анализ тональности на основе словаря и правил (RuSentiLex, RuReviews) | [lab2-sentiment](lab2-sentiment) | |
| 3 | Классификация отзывов (наивный Байес и логистическая регрессия) | [lab3-classification](lab3-classification) | |
| 4 | Анализ тональности с Word2Vec и FastText | [lab4-embeddings](lab4-embeddings) | |

## Запуск

Каждая работа — ноутбук Jupyter, выполняется целиком (Run all).

- ЛР1: библиотеки ставятся первой ячейкой ноутбука; исходный текст и эталонная разметка встроены в ноутбук.
- ЛР2: `pip install -r requirements.txt`; словарь RuSentiLex и корпус RuReviews скачиваются автоматически.
- ЛР3 и ЛР4: установите зависимости командой `python -m pip install -r requirements.txt` в папке выбранной работы. При выполнении всех ячеек ноутбук скачает RuReviews, обучит модели и сохранит результаты.

В папке каждой работы есть отчёт Word с исходным кодом в приложении.
