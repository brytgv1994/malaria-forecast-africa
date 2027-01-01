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

**Why cases are low from June to December**
Malawi rains usually from November to April. From the chart, cases rise in December, maybe because mosquitos and parasites need time to develop and peak in January and March. 
**Does temperature also play role?**

See `notebooks/first.ipynb` for the full working.
