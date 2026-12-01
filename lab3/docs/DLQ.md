# Черга недоставлених повідомлень (DLQ)

DLQ (dead-letter queue) — це окрема черга, у яку SQS переносить повідомлення, які не вдалося обробити кілька разів поспіль. Так «погане» повідомлення не губиться і не блокує основну чергу.

## Налаштування

Описано в `terraform/sqs.tf`:

| Параметр | Значення | Пояснення |
|---|---|---|
| Основна черга | `iot-lab3-measurements` | сюди пише приймач |
| Черга DLQ | `iot-lab3-measurements-dlq` | зберігає повідомлення 14 діб (максимум) |
| `maxReceiveCount` | **3** | після 3 невдалих спроб повідомлення переходить у DLQ |
| `visibility_timeout_seconds` | 90 | через стільки секунд невдале повідомлення знову стає доступним для обробки |

Обробник повертає список невдалих повідомлень (`batchItemFailures`), тому одне «погане» повідомлення не блокує решту пакета.

## Що вважається невдалою обробкою

Повідомлення, яке пройшло перевірку в приймачі, зазвичай обробляється без проблем. Невдача можлива, якщо:

- повідомлення потрапило в чергу в обхід приймача і в ньому немає обов'язкових полів або це не JSON;
- невідомий тип датчика або одиниця виміру;
- база тимчасово недоступна (тоді повторна спроба зазвичай допомагає).

## Демонстрація

Приймач відхиляє некоректні дані (`400`), тому «погані» повідомлення надсилаємо **напряму в чергу**. `$Q` і `$DLQ` — адреси черг з `terraform output`.

```powershell
$Q   = terraform -chdir=terraform output -raw queue_url
$DLQ = terraform -chdir=terraform output -raw dlq_url

# 1. Запустити емулятор в іншому вікні, щоб обробка йшла паралельно

# 2. Надіслати два «погані» повідомлення
aws sqs send-message --queue-url $Q --message-body "це не JSON" --region eu-north-1
aws sqs send-message --queue-url $Q --region eu-north-1 --message-body '{\"sensor_id\":\"temp-01\",\"sensor_type\":\"pressure\",\"value\":1,\"unit\":\"Pa\",\"location\":{\"lat\":1,\"lon\":1},\"measured_at\":\"2026-11-21T18:00:00Z\",\"message_id\":\"11111111-1111-1111-1111-111111111111\",\"received_at\":\"2026-11-21T18:00:01Z\"}'

# 3. Дивитися журнал обробника: рядки "failed" з receive_count 1, 2, 3
aws logs tail /aws/lambda/iot-lab3-processor --follow --region eu-north-1 --filter-pattern failed

# 4. Приблизно через 5 хвилин повідомлення мають бути в DLQ
aws sqs get-queue-attributes --queue-url $DLQ --attribute-names ApproximateNumberOfMessages --region eu-north-1
aws sqs receive-message --queue-url $DLQ --max-number-of-messages 5 --region eu-north-1
```

## Результат прогону

Емулятор працював паралельно. Журнал обробника для двох «поганих» повідомлень:

```
{"status": "failed", "sqs_message_id": "12fd1fbe-...", "receive_count": "1", "error": "JSONDecodeError: Expecting value: line 1 column 1 (char 0)"}
{"status": "failed", "sqs_message_id": "2a5db536-...", "receive_count": "1", "error": "ValueError: invalid message: [{'field': 'sensor_type', 'message': 'must be one of: temperature, humidity, light, camera'}]"}
... те саме з receive_count "2" і "3" ...
```

Після третьої спроби обидва повідомлення опинилися в DLQ (`ApproximateNumberOfMessages` = 2) із початковим текстом. Весь цей час нормальні повідомлення оброблялися (рядки `"status": "stored"`), а `GET /stats` показував, що записів у базі стає більше. Збій двох повідомлень не зупинив обробку решти.

## Хто і як розбирає DLQ

Повідомлення в DLQ означає, що якесь вимірювання не потрапило в базу. Розбирає це інженер, який супроводжує систему:

1. **Дізнатися про проблему.** Налаштувати сигнал CloudWatch на метрику `ApproximateNumberOfMessagesVisible` черги DLQ (більше 0) і сповіщення на пошту. Без сигналу повідомлення можна довго не помічати, а зберігаються вони лише 14 діб.
2. **З'ясувати причину.** Переглянути повідомлення (`receive-message` з `--visibility-timeout 0`, щоб воно не зникло) і знайти помилку в журналі обробника за `message_id`.
3. **Виправити причину.** Помилка в коді чи даних датчика, нова одиниця виміру, недоступна база тощо.
4. **Повернути в обробку.** Перенести повідомлення назад в основну чергу: `aws sqs start-message-move-task --source-arn <arn DLQ> --destination-arn <arn основної черги>` або кнопка «Start DLQ redrive» в консолі SQS. Дублів не буде: їх відсікає унікальний `message_id`.
5. **Або відкинути.** Якщо дані безнадійно пошкоджені, видалити повідомлення з DLQ (`delete-message` чи `purge`) і записати, що сталося.

Правило: DLQ має бути порожньою. Якщо в ній накопичуються повідомлення, система втрачає дані.
