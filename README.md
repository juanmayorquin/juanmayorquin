# Hi, I'm Juan Mayorquín

**Data & Analytics Engineer** based in Cali, Colombia.

I build data pipelines, lakehouses and dashboards that turn messy operational data into something people can trust and act on. I come from full-stack web development, so I like shipping the whole thing: ingestion, modeling, and the interface on top.

## What I'm working on

- Data management in banking: validating the migration of Power BI reports from on-premise to AWS, moving KNIME workflows to AWS Glue, and monitoring hourly loads into the cloud warehouse.
- Preparing for **DP-700** (Microsoft Fabric Data Engineer Associate): PySpark, Delta Lake and Fabric pipelines.
- Running a self-hosted Linux homelab to learn infrastructure hands-on: systemd, networking, Docker Compose, Postgres and monitoring.

## Stack

| Area | Tools |
|---|---|
| Data engineering | Python, SQL, AWS Glue, AWS DMS, Docker, MinIO, ClickHouse, PostgreSQL |
| Analytics & BI | Power BI, DAX, Power Query, pandas, scikit-learn, Jupyter |
| Automation | Power Platform (Power Automate, Power Apps), Excel |
| Web | TypeScript, React, Next.js, Node.js, Express, MongoDB |

## Featured project

### [valora-etl-pipeline](https://github.com/juanmayorquin/valora-etl-pipeline)

From 50,000 real estate listings to a model that values a property for sale and for rent.

- Six-stage ETL (extract, detail, transform, enrich, load, train) where every stage validates itself and fails loudly.
- Lakehouse with **MinIO** (bronze, silver, gold) as the source of truth and **ClickHouse** as the warehouse.
- Quantile models with a calibrated 80% confidence range: R² of 0.92 for sale and 0.90 for rent on unseen data.
- FastAPI web app that compares each valuation against nearby listings. Runs with one `docker compose up`.

## Other projects

- [my-url-shortener](https://github.com/juanmayorquin/my-url-shortener): URL shortener with custom codes. Express, TypeScript, Prisma, PostgreSQL and Next.js.
- [lumapp-bio](https://github.com/juanmayorquin/lumapp-bio): offline-first PWA for lower back care education. Next.js.

## Background

- Multimedia Engineer, Universidad Autónoma de Occidente.
- Specialization in Big Data Analytics, Universidad Autónoma de Occidente (graduating 2027).
- Built Excel and Power Automate reporting systems for workforce management (adherence, attendance and absenteeism) in a contact center.

## Contact

[LinkedIn](https://linkedin.com/in/juan-mayorquin) · juanjosemayorquincabrera@gmail.com

Spanish (native) · English (fluent)
