# Remote jobs by country

How many remote jobs are open to people in each country, counted every day from the job boards of more than 7,500 companies. One CSV for today and one with every day's table, so you can see how it changes. Free to reuse under CC BY 4.0.

Made by [Remotejobify](https://remotejobify.app/). The same table, with links to each country's jobs, is at [Where remote jobs are really open](https://remotejobify.app/reports/where-remote-jobs-are-open/).

## Today's numbers

<!-- numbers:start -->
On 22 December 2026, 26,681 remote jobs were open to people in the US (49.8% of all the remote jobs we list), 4,220 to people in the UK (7.9%) and 3,534 to people in Germany (6.6%). Remote jobs were open to people in 236 countries in all.

| Country | Remote jobs open | Share of all remote jobs | Open to anyone, anywhere | Change on a week ago |
| --- | ---: | ---: | ---: | --- |
| United States | 26,681 | 49.8% | 1.8% | down 2% |
| United Kingdom | 4,220 | 7.9% | 11.3% | down 2% |
| Canada | 4,152 | 7.7% | 11.5% | down 3% |
| Philippines | 3,554 | 6.6% | 13.4% | down 1% |
| Germany | 3,534 | 6.6% | 13.5% | down 3% |
| Poland | 2,767 | 5.2% | 17.2% | down 2% |
| Spain | 2,571 | 4.8% | 18.6% | down 3% |
| France | 2,326 | 4.3% | 20.5% | down 3% |
| Netherlands | 2,207 | 4.1% | 21.6% | down 2% |
| Mexico | 2,116 | 3.9% | 22.5% | down 2% |
| Portugal | 2,080 | 3.9% | 22.9% | down 2% |
| Argentina | 2,032 | 3.8% | 23.5% | down 2% |
| Colombia | 2,019 | 3.8% | 23.6% | down 2% |
| Romania | 2,018 | 3.8% | 23.6% | down 2% |
| Ireland | 1,995 | 3.7% | 23.9% | down 3% |
| Brazil | 1,978 | 3.7% | 24.1% | down 3% |
| India | 1,974 | 3.7% | 24.2% | down 3% |
| Italy | 1,938 | 3.6% | 24.6% | down 2% |
| Bulgaria | 1,876 | 3.5% | 25.4% | down 2% |
| Czechia | 1,868 | 3.5% | 25.5% | down 3% |
| Ukraine | 1,840 | 3.4% | 25.9% | down 1% |
| Hungary | 1,834 | 3.4% | 26.0% | down 2% |
| Lithuania | 1,781 | 3.3% | 26.8% | down 2% |
| Estonia | 1,780 | 3.3% | 26.8% | down 3% |
| Sweden | 1,773 | 3.3% | 26.9% | down 2% |

Every country is in [data/latest.csv](data/latest.csv). [data/history.csv](data/history.csv) has all 33 days since 20 November 2026.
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
