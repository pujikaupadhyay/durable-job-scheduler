# Durable Job Scheduler

Spring Boot scaffold for a scheduler that will run recurring jobs such as a daily sales report.

## Local development

Use JDK 21 or newer and the included Maven Wrapper. On Windows, make sure `JAVA_HOME` points to your JDK.

```powershell
.\mvnw.cmd verify
.\mvnw.cmd spring-boot:run
```

To provision a separate, empty PostgreSQL database with Docker Compose:

```powershell
$env:POSTGRES_PASSWORD = Read-Host "Choose a local database password"
docker compose up -d
```

The database is named `durable_job_scheduler`, uses the `scheduler` login, and listens on localhost port 5432. The app starts independently. The database connection and code-first schema are the next changes.

## Planned data model

| Table | Fields |
| --- | --- |
| Sale | Id, EmployeeId, DiscountProvided, TransactionId, SaleValue, TimeOfSale, SaleStatus, CustomerId |
| Transaction | Id, ModeOfPayment (enum), Status, Value, TransactionTime |
| Employee | Id, Name, EmailId, PhoneNo, Status (FTE, PTE, Intern), JoiningDate |
| Customer | Id, Name, PhoneNo, EmailId, OnboardingDate |
| Job | Id, Key, CronSchedule |
| JobExecution | Id, JobId, ScheduledFor, Status, StartedAt, FinishedAt, ErrorMessage |

- Sale references Employee, Customer, and Transaction. SaleValue is the final sale amount after discount. The daily report totals completed sales with successful payments.
- Job defines what runs and when, using Spring's six-field cron format. For example, `0 0 2 * * *` runs daily at 2 a.m. in the configured scheduler time zone.
- JobExecution references Job. Insert a row when a worker starts an attempt, then record its outcome. Each retry has its own row and may share JobId and ScheduledFor with earlier attempts. Waiting work has no execution row.
