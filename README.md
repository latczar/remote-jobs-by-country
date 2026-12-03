# Remote jobs by country

How many remote jobs are open to people in each country, counted every day from the job boards of more than 7,500 companies. One CSV for today and one with every day's table, so you can see how it changes. Free to reuse under CC BY 4.0.

Made by [Remotejobify](https://remotejobify.app/). The same table, with links to each country's jobs, is at [Where remote jobs are really open](https://remotejobify.app/reports/where-remote-jobs-are-open/).

## Today's numbers

<!-- numbers:start -->
On 3 December 2026, 28,249 remote jobs were open to people in the US (49.3% of all the remote jobs we list), 4,413 to people in the UK (7.7%) and 3,802 to people in Germany (6.6%). Remote jobs were open to people in 236 countries in all.

| Country | Remote jobs open | Share of all remote jobs | Open to anyone, anywhere | Change on a week ago |
| --- | ---: | ---: | ---: | --- |
| United States | 28,249 | 49.3% | 1.7% | down 2% |
| Canada | 4,466 | 7.8% | 10.7% | down 2% |
| United Kingdom | 4,413 | 7.7% | 10.9% | no change |
| Germany | 3,802 | 6.6% | 12.6% | down 1% |
| Philippines | 3,621 | 6.3% | 13.3% | down 2% |
| Poland | 2,866 | 5.0% | 16.7% | down 2% |
| Spain | 2,722 | 4.8% | 17.6% | no change |
| France | 2,449 | 4.3% | 19.6% | down 1% |
| Netherlands | 2,323 | 4.1% | 20.7% | down 2% |
| India | 2,226 | 3.9% | 21.6% | down 5% |
| Mexico | 2,207 | 3.9% | 21.7% | down 3% |
| Brazil | 2,171 | 3.8% | 22.1% | down 3% |
| Portugal | 2,162 | 3.8% | 22.2% | down 1% |
| Colombia | 2,129 | 3.7% | 22.5% | down 4% |
| Ireland | 2,108 | 3.7% | 22.8% | up 1% |
| Argentina | 2,102 | 3.7% | 22.8% | down 3% |
| Romania | 2,099 | 3.7% | 22.9% | down 1% |
| Italy | 2,032 | 3.5% | 23.6% | down 1% |
| Czechia | 1,937 | 3.4% | 24.8% | down 1% |
| Bulgaria | 1,924 | 3.4% | 24.9% | down 1% |
| Ukraine | 1,907 | 3.3% | 25.2% | down 1% |
| Hungary | 1,886 | 3.3% | 25.5% | down 1% |
| Sweden | 1,886 | 3.3% | 25.5% | no change |
| Estonia | 1,847 | 3.2% | 26.0% | down 1% |
| Lithuania | 1,839 | 3.2% | 26.1% | down 1% |

Every country is in [data/latest.csv](data/latest.csv). [data/history.csv](data/history.csv) has all 14 days since 20 November 2026.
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
