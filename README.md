# Malaria Forecasting in Africa

**What this project does:** This project tries to predict malaria levels in African districts 1 to 3 months ahead, starting with Malawi. It compares simple statistical models with newer AI models to see which works best, and whether a model built for one country still works in another.

**Why I care about it:** Malaria rises and falls with the seasons, but a sudden
increase can still leave clinics short of tests, medicine and staff. An early
warning could give health teams time to prepare. I am building this project to
learn whether AI can really help with that in Africa, including in Zimbabwe.

**Note:** This is a learning project, not a tool for medical decisions.

## Findings so far

![Malaria by month in Malawi](figures/malawi_season.png)

**Malaria is seasonal.** Average rates are highest from January to May and
lowest in August.
**February's dip is mostly the calendar.** February looks lower than January
and March, but it has fewer days. Cases per day are about the same in all
three months.

**Why might malaria follow the rains**
Malawi rains usually fall from November to April. From the chart, cases rise in December, maybe because mosquitos and parasites need time to develop and peak in January and March. 
**Does temperature also play role?**

![Malaria by year in Malawi](figures/malawi_national.png)

**The data changed around 2011-2013.** The national rate fell by more than 60%
between 2010 and 2013, in all 27 districts. Changes in malaria testing may
explain part of this, but I can't prove it from this data.

**Quiet months are quieter now.** The average yearly low fell from 24.7 to 13.8
cases per 1,000, while the average peak stayed at about 40. I will train my
models on data from 2014 onwards because the seasonal pattern changed, and older data could make the models expect too many cases in quiet months.

**Simple guesses are hard to beat.** Average miss in cases per 1,000 people,
tested on 2021-2023 (lower is better):

| Months ahead | Latest known | Same month last year | Regression |
|---|---|---|---|
| 1 | **7.4** | 13.3 | 7.6 |
| 2 | 10.7 | 13.3 | **10.0** |
| 3 | 13.5 | 13.3 | **11.4** |

## Limitations
- District 10 is not in the dataset.
- Reported cases are not the same as true infections.

See `notebooks/first.ipynb` for the full working.

## Data

Monthly malaria cases for 27 districts in Malawi, January 2005 to December 2023.

Elling, M. T., Karnauskas, K., Kowalcyk, M., Mategula, D., Chirombo, J.,
Livneh, B., McCann, R., & Buchwald, A. (2025). *Malawi Malaria Incidence
2005-2023* [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.17161438

Licence: CC BY 4.0. The raw data is not stored in this repository. To run the
notebook, download the CSV from the link above and save it as
`data/raw/malawi.csv`.