# Remote jobs by country

How many remote jobs are open to people in each country, counted every day from the job boards of more than 7,500 companies. One CSV for today and one with every day's table, so you can see how it changes. Free to reuse under CC BY 4.0.

Made by [Remotejobify](https://remotejobify.app/). The same table, with links to each country's jobs, is at [Where remote jobs are really open](https://remotejobify.app/reports/where-remote-jobs-are-open/).

## Today's numbers

<!-- numbers:start -->
On 10 December 2026, 27,638 remote jobs were open to people in the US (49.5% of all the remote jobs we list), 4,402 to people in the UK (7.9%) and 3,682 to people in Germany (6.6%). Remote jobs were open to people in 236 countries in all.

| Country | Remote jobs open | Share of all remote jobs | Open to anyone, anywhere | Change on a week ago |
| --- | ---: | ---: | ---: | --- |
| United States | 27,638 | 49.5% | 1.8% | down 2% |
| United Kingdom | 4,402 | 7.9% | 11.0% | no change |
| Canada | 4,360 | 7.8% | 11.1% | down 2% |
| Germany | 3,682 | 6.6% | 13.2% | down 3% |
| Philippines | 3,627 | 6.5% | 13.4% | no change |
| Poland | 2,817 | 5.0% | 17.3% | down 2% |
| Spain | 2,680 | 4.8% | 18.1% | down 2% |
| France | 2,413 | 4.3% | 20.1% | down 1% |
| Netherlands | 2,293 | 4.1% | 21.2% | down 1% |
| Portugal | 2,155 | 3.9% | 22.6% | no change |
| Mexico | 2,144 | 3.8% | 22.7% | down 3% |
| Ireland | 2,093 | 3.7% | 23.2% | down 1% |
| Colombia | 2,089 | 3.7% | 23.3% | down 2% |
| Romania | 2,087 | 3.7% | 23.3% | down 1% |
| Brazil | 2,084 | 3.7% | 23.3% | down 4% |
| Argentina | 2,079 | 3.7% | 23.4% | down 1% |
| India | 2,051 | 3.7% | 23.7% | down 8% |
| Italy | 2,010 | 3.6% | 24.2% | down 1% |
| Czechia | 1,931 | 3.5% | 25.2% | no change |
| Bulgaria | 1,928 | 3.5% | 25.2% | no change |
| Ukraine | 1,881 | 3.4% | 25.8% | down 1% |
| Hungary | 1,877 | 3.4% | 25.9% | no change |
| Sweden | 1,854 | 3.3% | 26.2% | down 2% |
| Estonia | 1,836 | 3.3% | 26.5% | down 1% |
| Lithuania | 1,827 | 3.3% | 26.6% | down 1% |

Every country is in [data/latest.csv](data/latest.csv). [data/history.csv](data/history.csv) has all 21 days since 20 November 2026.
<!-- numbers:end -->

## The files

| File | What's in it |
| --- | --- |
| [data/latest.csv](data/latest.csv) | Today's table, one row per country, most jobs first. |
| [data/history.csv](data/history.csv) | Every day's table since this repo started, one row per country per day. |

Both have the same columns:

| Column | What it means |
| --- | --- |
| `date` | The day the jobs were counted (UTC). |
| `country_code` | Two-letter country code (ISO 3166-1). |
| `country` | The country's name. |
| `remote_jobs_open` | Remote jobs open that day that people living in the country can apply for. |
| `percent_of_all_remote_jobs` | `remote_jobs_open` as a share of every open remote job we list. |
| `percent_open_anywhere` | The share of the country's remote jobs that are open to anyone, anywhere. |

## How the jobs are counted

Remotejobify reads companies' own job boards every day, not job sites or reposts. A remote job counts for a country only if its listing names that country, names a region that includes it, or says it's open worldwide. A job open to all of Europe counts in every European country, so the rows add up to more than the number of jobs.

Hybrid and office jobs aren't counted. A job leaves the count the day it closes on the company's board.

The full method, with the proof line each job shows: [How we check who a job is open to](https://remotejobify.app/methodology/).

## Using the data

You can use it anywhere, including in articles, research and products, under [CC BY 4.0](LICENSE). Please credit Remotejobify and link to [remotejobify.app/reports/where-remote-jobs-are-open](https://remotejobify.app/reports/where-remote-jobs-are-open/). Quote numbers with their date: they change every day.

## The jobs themselves

- [Remote jobs open to people in the US](https://remotejobify.app/remote-jobs/united-states/)
- [Remote jobs open to people in the UK](https://remotejobify.app/remote-jobs/united-kingdom/)
- [Remote jobs open to people in Europe](https://remotejobify.app/remote-jobs/europe/)
- [Remote jobs open worldwide](https://remotejobify.app/remote-jobs/worldwide/)
- [Match me](https://remotejobify.app/match/): paste your CV and see the open remote jobs that fit it best.

## How this repo updates

A GitHub Action ([update.yml](.github/workflows/update.yml)) runs every morning after Remotejobify's daily crawl. It reads [the table](https://remotejobify.app/reports/where-remote-jobs-are-open.csv), checks it looks right, adds it to the history and rewrites the numbers above. If the table looks wrong, it changes nothing and tries again later. `node --test "scripts/*.test.mjs"` runs the checks.
