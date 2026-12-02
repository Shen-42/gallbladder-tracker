# Gallbladder Meal and Symptom Tracker

[![Demo](https://img.shields.io/badge/demo-GitHub%20Pages-2ea44f)](https://shen-42.github.io/gallbladder-tracker/)

**Which meals came before the pain?** This is a single-user web app for people with a gallbladder problem. You log
what you eat and when pain starts. It works out the fat in each meal and shows whether high-fat meals are followed
by pain more often than low-fat ones.

**[Try the demo](https://shen-42.github.io/gallbladder-tracker/)**: the app's pages filled with made-up data.
It is read-only. To log your own meals, run it yourself with Docker ([Installation](#installation)).

> **Not medical advice.** This app keeps a record for you and your doctor. It does not diagnose,
> recommend treatment, or tell you what to eat. Your fat limit should come from your doctor or dietitian.

## Why I built this

On a weekend trip with friends, I felt nauseous all day and had pain in the upper right of my abdomen that
I tried to ignore. Early the next morning it was bad enough that I called an ambulance, and I was diagnosed
with cholecystitis, an inflamed gallbladder. My doctor told me to watch what I ate, especially fat. I found
that hard to do day to day, and my symptoms came back because of it.

So I built this tracker for myself, to keep an honest record of what I eat and when the pain comes, and for
anyone else who finds it hard to keep track of their diet with a gallbladder problem.

## What you can do

- **Log a meal in a few taps.** Type a food and the app finds its fat content in
  [USDA FoodData Central](https://fdc.nal.usda.gov/). Enter grams or portions (e.g. 2 eggs). Foods you've logged
  before are remembered, and "Same as before" logs a past meal again with one tap.
- **Log pain the moment it starts.** Tap a number from 0 to 10 and it's saved with the time. Fill in when it ended,
  where it hurt, and a note later.
- **See each day on a timeline.** Meals show their fat total against your limit, and meals over the limit are marked.
- **Set your own fat limit.** It defaults to 10 g per meal; change it in Settings to your doctor's number.
- **Read the summary.** A table shows how many meals over and within your limit were followed by pain, plus the median
  time from meal to pain.
- **Find foods that come before pain.** For each food eaten in at least 10 meals, a permutation test checks whether
  its meals were followed by pain more often than chance would explain.
- **See a chart** of fat per meal and pain over the last 30 days.
- **Take a report to appointments.** A one-page PDF for the dates you pick: the counts, the chart, and every pain entry.
- **Share with your doctor.** Make a read-only link that lasts 7, 30, or 90 days. You can turn it off at any time.
- **Keep your data.** Download every meal and pain entry as CSV files.

## How it works

The app is a [Spring Boot](https://spring.io/projects/spring-boot) server that renders its pages with
[Thymeleaf](https://www.thymeleaf.org/) and stores data in [PostgreSQL](https://www.postgresql.org/). There is one
login, set by environment variables.

A meal counts as **followed by pain** if pain started at the time of the meal or within the lookback window after it
(6 hours unless you change it in Settings). A meal is **over** if its fat total is above your limit; a meal exactly at
the limit counts as within. Meals from the last few hours are left out until their window ends, because pain could
still follow. Percentages stay hidden until you've logged 5 pain entries, because with fewer, one entry more or less
swings them a lot. The app's **How this is calculated** page (linked from the summary) explains the table, the
median, and the permutation test in full.

## Installation

### Requirements

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (or Docker Engine with the Compose plugin)

### Steps

1. Clone the repo:
   ```bash
   git clone https://github.com/Shen-42/gallbladder-tracker.git
   cd gallbladder-tracker
   ```
2. Set your time zone. Open `compose.yaml` and change `TZ: Asia/Shanghai` to your
   [time zone name](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) (e.g. `America/New_York`).
   Meal times and "now" use this zone.
3. Start the app with a password of your choice:
   ```bash
   APP_PASSWORD=choose-a-password docker compose up --build
   ```
4. Open http://localhost:8080 and log in as `me` with that password.

Your data lives in the `pgdata` Docker volume, not in the repo, so it survives restarts.

### Food search key

Food search uses USDA's `DEMO_KEY` unless you give it your own, and `DEMO_KEY` allows only a few searches an hour.
Get a free key at https://fdc.nal.usda.gov/api-key-signup and start the app with it:

```bash
USDA_API_KEY=your-key APP_PASSWORD=choose-a-password docker compose up --build
```

If a search fails, the form says so and you enter the fat per 100 g yourself.

### Settings you can change

| Variable | What it does | Default |
| --- | --- | --- |
| `APP_PASSWORD` | The login password. The app won't start without it. | none |
| `APP_USERNAME` | The login name. | `me` |
| `USDA_API_KEY` | Key for food search. | `DEMO_KEY` |
| `TZ` (in `compose.yaml`) | Time zone for meal times. | `Asia/Shanghai` |

## Usage

1. **Log a meal.** On the timeline, tap **Log a meal**, type a food, pick an amount, and save. A food you haven't
   logged before asks for its fat per 100 g once; USDA search fills it in for you.
2. **Log pain.** Tap **Log pain**, then the number for how bad it is. Add the details later from the timeline.
3. **Check the summary** after a week or two. It shows whether high-fat meals are followed by pain more often.
4. **Before an appointment,** go to **Summary → Report for appointments**, pick the dates, and download the PDF. Or go
   to **Settings → Share with your doctor** and send them a link.
5. **To back up your data,** go to **Settings → Download CSV**. You get a zip with `meals.csv` (one row per food eaten)
   and `episodes.csv`.

"Stay logged in" keeps a device logged in for 30 days. Changing the password logs every device out.

## Support

Open an issue on the [GitHub issue tracker](https://github.com/Shen-42/gallbladder-tracker/issues).

## Contributing

Issues and pull requests are welcome. For large changes, open an issue first so we can talk about it.

### Development setup

You need [Java 21](https://adoptium.net/) and Docker. The Maven wrapper (`./mvnw`) downloads Maven for you.

1. Start a PostgreSQL database on port 5432 with the name, user, and password the app expects
   (from `src/main/resources/application.properties`):
   ```bash
   docker run --rm -p 5432:5432 -e POSTGRES_DB=gallbladder -e POSTGRES_USER=gallbladder \
     -e POSTGRES_PASSWORD=gallbladder postgres:17
   ```
2. In another terminal, run the app from source:
   ```bash
   APP_PASSWORD=dev ./mvnw spring-boot:run
   ```
3. Open http://localhost:8080 and log in as `me` with password `dev`.

### Tests

```bash
./mvnw test
```

Tests use an in-memory [H2](https://www.h2database.com/) database, so they don't need Docker.

### The demo

The demo in `docs/` is a static copy of the app's pages, captured from a local run with made-up data and served by
GitHub Pages. Forms in it don't save.

## Built with

Java 21 and Spring Boot (web, security, data JPA), Thymeleaf for pages, PostgreSQL for storage,
[Chart.js](https://www.chartjs.org/) for the chart, and [OpenPDF](https://github.com/LibrePDF/OpenPDF) for the report.

## Data and credits

- Food fat values from [USDA FoodData Central](https://fdc.nal.usda.gov/), U.S. Department of Agriculture,
  Agricultural Research Service.
- The default limit of 10 g of fat per meal is the top of the 5 to 10 g per meal often advised during a gallbladder
  flare-up or recovery. Use your doctor's or dietitian's number if it differs.

## License

[MIT](LICENSE)
