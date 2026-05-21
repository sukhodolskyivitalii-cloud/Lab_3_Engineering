# Лабораторна робота №3

## Склад роботи
- Python producer читає `Divvy_Trips_2019_Q4.csv`.
- Кожен CSV-запис перетворюється на JSON-подію.
- Події публікуються одночасно у `Topic1` і `Topic2`.
- Kafka-кластер запускається через Docker Compose: Zookeeper, два brokers, Kafka UI.

## Структура
```text
Lab_3/
├─ docker-compose.yml
├─ Divvy_Trips_2019_Q4.csv
├─ README.md
└─ producer/
   ├─ Dockerfile
   ├─ producer.py
   └─ requirements.txt
```

## Запуск
```bash
docker compose up --build
```

Kafka UI буде доступний за адресою `http://localhost:8088`.

## Перевірка
```bash
docker compose logs --tail=100 producer
```

У Kafka UI перевірити повідомлення в топіках `Topic1` і `Topic2`.
"# Lab_3_Engineering" 
"# Lab_3_Engineering" 
