# Задание 2. Проектирование решения
## Диаграмма контекста C4 целевого состояния системы

```mermaid
C4Context
    title Целевое состояние системы «Медикаменте» — C4 Context

    Person(patient, "Пациент", "Пациент")
    Person(receptionist, "Сотрудник ресепшена", "Сотрудник ресепшена")

    Enterprise_Boundary(medikamente, "МЕДИКАМЕНТЕ") {

        System(apiGateway, "API Gateway", "API Gateway")
        System(customerPortal, "Customer Portal", "Портал для клиентов")
        System(receptionPortal, "Reception Portal", "Портал для сотрудников ресепшена")
        System(paymentGW, "Payment Gateway", "Платёжный шлюз")
        System(labIntegration, "Laboratory Integration System", "Система интеграции с лабораторией")
        System(crm, "CRM", "CRM")
        System(kafka, "Kafka", "Брокер сообщений (Kafka)")
        System(dataLake, "Data Lake", "Озеро данных")

        System(privacyEngine, "Privacy & Security Engine", "Классификация и тегирование данных, управление согласиями, политики удаления по ФЗ-152")
        System(iamService, "IAM / RBAC", "Управление доступом: роли customer, manager, admin")
        System(auditLog, "Audit & Monitoring", "Аудит доступа к данным, мониторинг")
    }

    System_Ext(paymentSystem, "Payment System", "Внешняя платёжная система")
    System_Ext(pushServices, "Push Services", "Внешние системы уведомлений")

    Rel(patient, apiGateway, "HTTPS")
    Rel(receptionist, apiGateway, "HTTPS")

    Rel(apiGateway, customerPortal, "")
    Rel(apiGateway, receptionPortal, "")
    Rel(apiGateway, paymentGW, "")
    Rel(apiGateway, labIntegration, "")
    Rel(apiGateway, crm, "")
    Rel(apiGateway, iamService, "Авторизация")

    Rel(customerPortal, kafka, "")
    Rel(receptionPortal, kafka, "")
    Rel(paymentGW, kafka, "")
    Rel(labIntegration, kafka, "")
    Rel(crm, kafka, "")

    Rel(kafka, dataLake, "")

    Rel(paymentGW, paymentSystem, "Security protocol")
    Rel(customerPortal, pushServices, "Security protocol")

    Rel(privacyEngine, kafka, "Классификация потоков")
    Rel(privacyEngine, dataLake, "Политики обезличивания")
    Rel(iamService, auditLog, "Логи авторизации")
```
