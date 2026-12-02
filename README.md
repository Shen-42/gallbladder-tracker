# Gallbladder Meal and Symptom Tracker

[![Demo](https://img.shields.io/badge/demo-GitHub%20Pages-2ea44f)](https://shen-42.github.io/gallbladder-tracker/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

**Which meals came before the pain?** Log what you eat and when pain starts. The app works out the fat in each meal
and shows whether high-fat meals are followed by pain more often than low-fat ones.

**[Try the demo](https://shen-42.github.io/gallbladder-tracker/)**. It's filled with made-up data and is read-only.
To log your own meals, [run it yourself](#run-it-yourself).

> **Not medical advice.** This app keeps a record for you and your doctor. It does not diagnose, recommend
> treatment, or tell you what to eat. Your fat limit should come from your doctor or dietitian.

## Why I built this

On a weekend trip with friends to Guangxi, I felt nauseous all day and had pain in the upper right of my abdomen that
I tried to ignore. Early the next morning it was bad enough that I called an ambulance, and I was diagnosed
with cholecystitis, an inflamed gallbladder. My doctor told me to watch what I ate, especially fat. I found
that hard to do day to day, and my symptoms came back because of it.

So I built this tracker for myself, to keep an honest record of what I eat and when the pain comes, and for
anyone else who finds it hard to keep track of their diet with a gallbladder problem.

## What you can do

- **Log a meal in a few taps.** Type a food and the app looks up its fat in
  [USDA FoodData Central](https://fdc.nal.usda.gov/). Foods you've had before are remembered.
- **Log pain the moment it starts.** Tap 0 to 10 and it's saved with the time. Add the details later.
- **See each day on a timeline**, with meals over your fat limit marked. The limit is 10 g per meal unless you
  change it.
- **Read the summary.** How many meals over and within your limit were followed by pain, and the typical time
  from meal to pain.
- **Find foods that come before pain.** A permutation test flags foods whose meals are followed by pain more
  often than chance would explain.
- **Take it to your doctor.** Download a one-page PDF report, or send a read-only link that expires after 7, 30,
  or 90 days.
- **Keep your data.** Download every meal and pain entry as CSV.

## How it works

A meal counts as **followed by pain** if pain starts within 6 hours of it (you can change the window). It's
**over** if its fat is above your limit. Meals from the last few hours wait until their window ends, and
percentages stay hidden until you've logged 5 pain entries, so a single entry can't swing them. The app's
**How this is calculated** page, linked from the summary, explains the table and the permutation test in full.

It's one [Spring Boot](https://spring.io/projects/spring-boot) server with a
[PostgreSQL](https://www.postgresql.org/) database and a single login.

## Run it yourself

You need [Docker](https://www.docker.com/products/docker-desktop/).

```bash
git clone https://github.com/Shen-42/gallbladder-tracker.git
cd gallbladder-tracker
APP_PASSWORD=choose-a-password docker compose up --build
```

Open http://localhost:8080 and log in as `me` with your password. Your data is kept in a Docker volume, so it
survives restarts.

| Setting | What it does | Default |
| --- | --- | --- |
| `APP_PASSWORD` | Login password (required) | none |
| `APP_USERNAME` | Login name | `me` |
| `USDA_API_KEY` | Food search key. `DEMO_KEY` allows only a few searches an hour; get a [free key](https://fdc.nal.usda.gov/api-key-signup). | `DEMO_KEY` |
| `TZ` in `compose.yaml` | Your [time zone](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones), used for meal times | `Asia/Shanghai` |

Set them the same way as the password, e.g. `USDA_API_KEY=your-key APP_PASSWORD=... docker compose up --build`.

## Development

You need [Java 21](https://adoptium.net/) and Docker.

```bash
# Terminal 1: the database
docker run --rm -p 5432:5432 -e POSTGRES_DB=gallbladder -e POSTGRES_USER=gallbladder \
  -e POSTGRES_PASSWORD=gallbladder postgres:17

# Terminal 2: the app, on http://localhost:8080 (log in as me / dev)
APP_PASSWORD=dev ./mvnw spring-boot:run

# Tests (use an in-memory H2 database, no Docker needed)
./mvnw test
```

The demo in `docs/` is a static copy of the app's pages, captured from a local run with made-up data.

Issues and pull requests are welcome. For large changes, open an issue first.

## Links

| | |
| --- | --- |
| Demo | https://shen-42.github.io/gallbladder-tracker/ |
| Issues and questions | [GitHub issues](https://github.com/Shen-42/gallbladder-tracker/issues) |
| License | [MIT](LICENSE) |

## Built with

Java 21 and Spring Boot, with Thymeleaf for pages and PostgreSQL for storage;
[Chart.js](https://www.chartjs.org/) for the chart and [OpenPDF](https://github.com/LibrePDF/OpenPDF) for the report.

## Data and credits

- Food fat values from [USDA FoodData Central](https://fdc.nal.usda.gov/), U.S. Department of Agriculture,
  Agricultural Research Service.
- The 10 g default is the top of the 5 to 10 g of fat per meal often advised during a gallbladder flare-up or
  recovery. Use your doctor's or dietitian's number if it differs.

## License

[MIT](LICENSE). © 2026 Kevin Chen
