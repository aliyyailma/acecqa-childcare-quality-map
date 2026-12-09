# Quality and access in Australia's early education and care services

> Individual project for QBUS6860 Visual Data Analytics, University of Sydney, 2026.

## The problem

Working from the viewpoint of a data scientist at ACECQA (the Australian Children's Education & Care Quality Authority), I asked where quality gaps exist and which communities are underserved. The aim was to guide policy and investment decisions.

## Data

- **Services:** 17,663 approved services from ACECQA's [National Quality Agenda IT System (NQA ITS) register](https://www.acecqa.gov.au/resources/national-registers). The data has 103 variables, including ratings across 7 quality areas, capacity, service type, approval date and GPS location.
- **Remoteness:** the ABS Remoteness Areas 2021 shapefile, used to classify each service from Major City to Very Remote.
- **Cleaning:** 1,326 unrated services were left out of the quality analysis. Transport distances over 200 km were treated as errors.

The course version of the dataset adds distances to the nearest train and bus stations. Those columns were added by the teaching team, so that file is not included here.

## Approach

I used Matplotlib and Seaborn for the static charts and Plotly for the interactive maps and scatter plots. GeoPandas did a spatial join that matched each service's coordinates to its ABS remoteness area. The analysis ran in three streams: service quality, accessibility and sector operations.

## Key findings

- **The remoteness gap.** The share of services rated "Working Towards" the National Quality Standard rises from 8% in Major Cities to 25% in Very Remote areas.
- **States.** NT and WA have the highest share of services below standard. ACT and VIC lead on "Exceeding".
- **Quality areas.** Children's Health and Safety (QA2) and Governance and Leadership (QA7) are the weakest areas nationally. Collaborative Partnerships (QA6) is the strongest.
- **Transport.** Being close to public transport does not decide quality, but poor access shuts families without cars out of well-rated services.
- **Growth.** NSW and QLD grew fastest from 2008 to 2015. Approvals in every state have slowed since 2020, which points to a coming capacity risk.

![Remoteness gap](figures/remoteness_gap.png)

![Quality by state](figures/quality_by_state.png)

![Quality areas heatmap](figures/quality_areas_heatmap.png)

![Service map](figures/service_map.png)

## Recommendations

- Make NT a priority for investment, and launch a national governance and leadership (QA7) development program.
- Fund the expansion of remote services, and treat transport access as an equity policy, not only a quality measure.
- Watch the slowdown in approvals, and prioritise new services in NT and ACT.

## Interactive charts

The `interactive/` folder holds the Plotly charts as standalone HTML files. Download one and open it in a browser to zoom and hover.

## Repository contents

```
notebooks/acecqa_analysis.ipynb
slides/acecqa_presentation.pdf
interactive/        Plotly maps and charts (HTML)
figures/            slide images used above
```

## Tools

Python, pandas, Matplotlib, Seaborn, Plotly, GeoPandas, Shapely
