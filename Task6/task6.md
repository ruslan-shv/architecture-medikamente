# Задание 6. Классификация данных

## Диаграмма C2 - движок классификации данных

```mermaid
C4Container
    title Движок классификации данных - C4 Container

    Container_Boundary(medikamente, "МЕДИКАМЕНТЕ") {

        Container(oneTrust, "OneTrust", "Privacy Management", "Каталог данных: схемы, теги конфиденциальности, политики обработки")

        Container_Boundary(airflow, "AirFlow (Apache AirFlow)") {
            Container(ingestion, "DataIngestion", "DAG:Python", "Читает данные из Kafka и источников. Приводит к единому формату")
            Container(classifier, "DataClassifier", "DAG:Python", "Сопоставляет поля с каталогом OneTrust. Присваивает теги конфиденциальности")
            Container(protector, "DataProtector", "DAG:Python", "Зануляет, маскирует или шифрует данные в зависимости от тегов")
            Container(writer, "DataWriter", "DAG:Python", "Записывает данные в соответствующий слой Data Lake")
        }

        ContainerDb(dataLake, "Data Lake", "S3 + Apache Iceberg", "Слои: raw, clean, sensitive")
    }

    Person(analyst, "Бизнес-аналитик", "Аналитик")

    Rel(ingestion, classifier, "")
    Rel(classifier, oneTrust, "Получение схем и тегов")
    Rel(classifier, protector, "")
    Rel(protector, writer, "")
    Rel(writer, dataLake, "Запись")
    Rel(analyst, dataLake, "Обезличенные данные")
```

## Описание

Движок классификации реализован как набор DAG-задач в Apache AirFlow:

1. **DataIngestion** - читает данные из Kafka и других источников, приводит к единому формату
2. **DataClassifier** - сопоставляет поля с каталогом OneTrust, присваивает теги конфиденциальности
3. **DataProtector** - применяет зануление, маскирование или шифрование в зависимости от тегов
4. **DataWriter** - записывает данные в соответствующий слой Data Lake (raw / clean / sensitive)

**OneTrust** хранит каталог данных: схемы, теги, политики обработки конфиденциальных данных.

## Метрики эффективности классификации

| Метрика | Описание |
|:-:|:-:|
| Доля классифицированных полей | Процент полей, которым присвоен тег |
| Количество неопознанных полей | Новые поля, не найденные в каталоге OneTrust |
| Время обработки пакета | Среднее время от приёма до записи в Data Lake |

## Масштабируемость

- AirFlow - горизонтальное масштабирование воркеров (CeleryExecutor / KubernetesExecutor)
- Data Lake (S3 + Iceberg) - масштабируется по объёму без ограничений
- Kafka - добавление партиций при росте потока данных
