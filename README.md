# Deutsche Bahn delays, April 2026

Still in progress. The data part is done and the files for Power BI are ready. The dashboard is next.

## What this is about

Everyone in Germany has a story about a late train. I wanted to look at the actual numbers.

I imagined someone at Deutsche Bahn who has to decide where to spend money and staff to cut delays. To help with that, the project answers four questions:

1. How bad are delays overall?
2. Which trains are the worst?
3. When do delays happen (time of day, day of week)?
4. Where do they happen (which stations)?

It only describes what happens, when and where. The data has nothing about weather or causes, so I don't try to explain why trains are late, and I don't predict anything. I only use one month, April 2026.

## What I found so far

- About 1 in 7 stops is more than 5 minutes late (13.9% of 13.9 million stops that actually ran). The average delay is 2.9 minutes.
- Long distance trains (ICE, IC, EC) are by far the worst. On average they're almost 10 minutes late, and more than 1 in 3 of their stops is over 5 minutes late. For the S-Bahn it's about 1 in 9.
- Delays build up during the day. The lowest is at 4 in the morning (1.3 min on average), then it goes up almost every hour until 18:00 (3.7 min).
- Weekdays are worse than weekends. Sunday is the best day (2.1 min), Thursday the worst (3.4 min).
- Busy doesn't mean late. Berlin Ostkreuz, the busiest station, has 3.8% of stops more than 5 minutes late. Düsseldorf Hbf, also in the top 5, has 28.3%, more than 1 in 4. Probably because the Berlin stations are mostly S-Bahn, while Düsseldorf has many long distance and regional trains. So "where" is partly "which trains stop there".
- 2.97% of all stops were cancelled.

I only have one month, so I can't say whether things are getting better or worse.

## The data

The data comes from [piebro/deutsche-bahn-data](https://huggingface.co/datasets/piebro/deutsche-bahn-data) on Hugging Face, which collects Deutsche Bahn's public timetable data. It's licensed CC BY 4.0 (data by Deutsche Bahn, dataset by piebro).

I used one file, `data-2026-04.parquet`, with 14,555,946 rows. One row is one train stopping at one station. So when I talk about "average delay", it's per stop, not per train.

Things I noticed while cleaning:

- 261,049 rows have no delay recorded. They're also exactly the rows without a train type. I removed them, because a missing delay doesn't mean the train was on time, and keeping them would make the % of late trains look better than it is.
- About 80% of those broken rows are stamped at exactly midnight. That made midnight look strange at first.
- `train_line_ride_id` is not one trip. The same ID comes back every day, so one trip is the ID plus the date.
- There are 112 different train types, many of them are names of private train companies. I put them into four groups: long distance, DB regional, S-Bahn, and other companies plus buses.
- April 2026 has five Wednesdays and Thursdays but only four of every other day, so I compare days by their average, not by totals.
- 8 April was a strange day. The source has no data for S-Bahn and DB regional trains between 1:00 and 6:00, and after that every S-Bahn stop was cancelled until 10:00.
- Cancelled stops still have a delay value. It turned out to be the last forecast before the train was cancelled (mostly 0). Since the train didn't run, I left cancelled stops out of the delay numbers and only use them for the cancellation rate.
- 141 delays were extreme (more than 1 hour early or more than 5 hours late, up to +2,795 minutes). Two of them are exactly 24 hours off, so the date was wrong in the source. I removed all 141 as likely errors. It doesn't change the results: the average stays at 2.97 minutes either way. Trains that were a minute or two early are real and stay in.

## How I did it

1. Looked at the data with DuckDB (SQL inside Python): columns, size, what's missing and whether the gaps are connected.
2. Cleaned it: kept only stops with a known delay and station, and removed 141 extreme values. That leaves 14,292,859 rows. After every step I checked the row count against numbers I already knew.
3. Added columns for the hour, the weekday, "more than 5 min late", "cancelled" and the train group. Delay numbers leave out cancelled stops.
4. Summarised everything into two small CSV files for Power BI, one by date, hour and train group (2,870 rows) and one by station (5,320 rows). They only contain counts and sums, not averages, so Power BI can calculate correct averages and percentages at any level. Adding the rows up gives back exactly the same totals as the full data.
5. Next: build the Power BI dashboard with measures for average delay, % late, cancellation rate and a comparison with the previous period.

All the steps, with notes on why I did them and what went wrong, are in `notebooks/01_explore_and_clean.ipynb`.

## Folders

```
db_project/
├── data/
│   └── raw/          the parquet file (not on GitHub, too big)
├── notebooks/        the analysis notebooks
├── output/           the two CSV files for Power BI
├── powerbi/          the Power BI file
├── images/           dashboard screenshots
└── README.md
```

## Run it yourself

1. Download `data-2026-04.parquet` from the Hugging Face link above and put it in `data/raw/`.
2. Install the two packages: `pip install duckdb pandas`
3. Open `notebooks/01_explore_and_clean.ipynb` and run all cells. It also writes the two CSV files into `output/`.

## Dashboard

Screenshots will go here once it's done.

## Tools

Python, DuckDB, pandas, Jupyter, Power BI
