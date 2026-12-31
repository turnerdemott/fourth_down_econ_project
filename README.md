# fourth_down_econ_project

**Are NFL coaches brave enough with their 4th down calls?**

This project estimates the win-probability-maximizing decision (go for it vs. kick) on every NFL fourth down and compares it with what teams actually did. It started as my final project for a Machine Learning and Big Data in Economics class, and I'm now extending it.

## Repository layout

```
fourth_down_model/
├── README.md
└── initial_econ_project/                  # Original class submission (frozen, do not edit)
    ├── final_project.qmd / .pdf           # Final paper: code + write-up
    ├── final_project_proposal.qmd / .pdf  # Project proposal
    └── final_project_progress_report.qmd  # Mid-project progress report
```

### About `initial_econ_project/`

This folder holds the project exactly as I submitted it for the class, and it stays untouched. New work goes outside this folder: copy or reuse the code there as a starting point, but don't change the originals. That keeps the submitted version available for reference and comparison.

## The original project

**Question:** Do NFL teams go for it on fourth down as often as win-probability maximization recommends, and how much win probability do they give up when they kick instead?

**Data:** nflverse play-by-play data (via `nflreadr`), regular-season fourth downs from 2016–2025. The 2015 season is loaded only to measure team strength going into Week 1 of 2016. Plays with no real decision are dropped: no-plays, kneels, spikes, and the final two minutes of games decided by more than three scores. That leaves about 37,000 regulation fourth downs.

**Methods:**

1. **Logistic regression** for the chance of converting a fourth down, using yards to go, yard line, prior-week offensive and defensive EPA per play, and trailing late. A version trained on third downs checks for selection bias.
2. **Random forest** (`ranger`) as a more flexible alternative conversion model.
3. **Win-probability comparison:** nflfastR's spread-adjusted win probability model, combined with the conversion, field goal, and punt models, gives the expected win probability of going for it, kicking a field goal, and punting.
4. **Decision trees** (`rpart`) that describe how coaches actually decide, compared with a tree fit to the model's recommendations.

**Main findings:**

- The model recommends going for it on about 42% of fourth downs. Teams went for it on about 18%.
- The gap is largest on 4th-and-2 through 4th-and-5.
- Kicking when the model said go cost about **144 expected wins over ten seasons**, roughly 0.45 wins per team per season. Going for it when the model said kick cost only about 14.
- Teams are becoming more aggressive. When the model said go, they went for it 22% of the time in 2016 and 40% in 2025.
- The logistic regression and random forest agree on 90% of plays, and the random forest did not predict better, so the recommendations use the logistic model.

**Main limitations:** a conversion is assumed to gain exactly the yards needed, the clock does not run, kickoffs start at the 25, and overtime is excluded. Selection bias in fourth-down attempts may remain, some direct-snap fakes are missed, and summed win probability is only a rough measure of wins. The full discussion is in [initial_econ_project/final_project.pdf](initial_econ_project/final_project.pdf).

## Reproducing the original analysis

The paper is a [Quarto](https://quarto.org/) document written in R that renders to PDF with Typst.

1. Install R and Quarto.
2. Install the R packages:
   ```r
   install.packages(c("nflreadr", "nflfastR", "dplyr", "readr", "ggplot2",
                      "ranger", "rpart", "rpart.plot", "scales"))
   ```
3. Render the paper:
   ```sh
   cd initial_econ_project
   quarto render final_project.qmd
   ```

The first render downloads about ten seasons of play-by-play data, so it takes a while. The load step is cached after that. The random seed is `2026`.

## Next steps

Planned extensions beyond the class project:

- Bootstrap the conversion model to put a confidence range on each recommendation, separating confident calls from toss-ups
- Relax the simplifying assumptions: realistic yards gained on conversions, clock runoff, and actual kickoff outcomes
- Include overtime
- Break the results down by coach rather than by team

## Acknowledgments

Data comes from the [nflverse](https://github.com/nflverse) project (`nflreadr`, `nflfastR`).
