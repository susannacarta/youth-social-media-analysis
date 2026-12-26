# Beyond screen time: Young people's motivations for social media use and their positive and negative experiences

This project examines how adolescents' motivations for using social media are associated with positive and negative experiences on these platforms. It uses Flash Eurobarometer 579, a survey of 26,297 adolescents aged 13–18 across the 27 EU Member States.

## **Research brief:** [Read the research brief (PDF)] (Research brief_Susanna Carta.pdf)

## Research question

How are adolescents' motivations for using social media associated with their positive and negative experiences on these platforms?

## Data and methods

The analysis uses Flash Eurobarometer 579 microdata, obtained from the [GESIS Data Archive (ZA9166)](https://search.gesis.org/research_data/ZA9166). The notebook imports the SPSS dataset into Python and includes data inspection and preparation, exploratory factor analysis, scale construction, descriptive statistics and two multiple linear regression models. The models examine associations between nine motivations for social media use and positive and negative experiences, accounting for age, gender, time spent on social media and place of residence.

The microdata are not included in this repository. Obtain the SPSS file from GESIS and place `youth.sav` in the same folder as the notebook before running it.

## Main findings

- Staying in contact with friends and family, meeting new people, following influencers and following the news were associated with more positive experiences, but not with negative ones.
- Expressing oneself or sharing content, participating in online discussions, and receiving likes, comments or followers were associated with both positive and negative experiences.
- More time spent on social media was associated with more negative experiences, with the strongest association among adolescents reporting five or more hours per day.

These are associations from cross-sectional survey data and should not be interpreted as causal effects.

## Files

- `youth_social_media_analysis.ipynb` — annotated Python notebook containing the analysis.
- `research_brief.docx` — accompanying research brief, including background, methods, findings, policy implications and references.

## Requirements

The notebook uses Python and the following packages: `pandas`, `numpy`, `matplotlib`, `seaborn` and `pyreadstat`. Install them with:

```bash
pip install pandas numpy matplotlib seaborn pyreadstat jupyter
```

## Data source

European Commission. (2026). *Flash Eurobarometer 579: Impact of excessive screen time and social media on young people's mental health*. GESIS Data Archive, ZA9166. https://doi.org/10.4232/1.14818
