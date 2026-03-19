# Competitive Chess Advantage Estimator

## Project Introduction and Data Collection
This repository contains a Machine Learning university-project analyzing data from high level online games played on the lichess.org platform. 

* **Data Source:** The dataset is sourced from the "Harezmi Lichess Elite Data" on Kaggle [https://www.kaggle.com/datasets/ahmeterdempamuk/harezmi-25-lichess-data?resource=download&select=cleaned_lichess_elite_2024-10_part2.pgn].
* **Selection:** Due to the massive volume of the full database (multiple years of monthly files), the data from the second half of **October 2024** was selected for this analysis to ensure a manageable sample of data (the latest update made to the dataset).
* **Data Format:** The raw data is in **PGN (Portable Game Notation)** format, which includes metadata (Elo ratings, Openings, Results) and the move sequences.

## Dataset Origin
Upon further research, the original source of the data was identified as the **Lichess Elite Database** (nikonoel.fr) [https://database.nikonoel.fr/].

* **Data Filtering:** This database only includes games between players rated at least 2500+ against opponents rated 2300+.
* While the Kaggle version being used has removed draws, understanding this origin allows for a better interpretation of the "high-level" logic the models will face.

## Project Scope
The predicted outcome is not an indication of the result of the game (which is uncertain), but aims to go beyond the simple connection of *higher rating => is a favorite to win*. 

The prediction serves as an indication of how much of a favorite the player with the higher rating is, based on additional data and the type of game. The models are designed not only for predictive accuracy but for interpretability, aiming to explain the outcomes and underlying elements which led there.

# Machine Learning Process

## Data Preparation / Feature Engineering
The project follows the complete data science pipeline, starting with a rigorous data engineering phase documented in notebook "01_data_prep":
* **Feature Selection:** Relevant metadata such as WhiteElo, BlackElo, and TimeControl was extracted to build a robust feature set.
* **Preprocessing:** To ensure the machine learning methods could be applied correctly, scaling and encoding of features were performed.

## Model Training
* **Models Trained:** Logistic Regression, Random Forest, and two other classification methods were implemented and optimized.
* **Parameter Tuning:** Each model underwent hyperparameter tuning to ensure the maximum predictive signal was extracted from the data.
* **Performance Analysis:** The models achieved an accuracy of approximately 63%. While chess is inherently unpredictable due to human error, this result represents a significant statistical lift over a random 50/50 baseline (No Information Rate: 52.98%), proving the model’s effectiveness as a "Statistical Probability Instrument" rather than a mere deterministic predictor.

## Interactive Elements
* **Interactive Summary:** The Shiny application provides a real-time summary of the findings, allowing users to input player ratings and match conditions.
* **Dynamic Visualization:** A custom Dynamic Balance Scale was developed using SVG and CSS injection.
* **Deployment:** The interactive Balance Scale is deployed online as a ShinyApp hosted by Posit: [https://armandveress.shinyapps.io/Competitive-Chess-Advantage-Estimator/](https://armandveress.shinyapps.io/Competitive-Chess-Advantage-Estimator/)

# Models Benchmarking Summary
* **Best Performance:** Logistic Regression (62.76% accuracy), Decision Tree (62.69%), and k-NN (62.43%) achieved nearly identical results. This suggests a consistent predictive ceiling for the current feature set in high-level chess.
* **The Complexity Paradox:** Surprisingly, the Random Forest model underperformed with an accuracy of 59.32%. The ensemble method struggled to find a clearer signal than individual trees, indicating that the relationships between chess ratings and outcomes are relatively linear and direct. This finding indicated that a simpler learning model would be better fitted for interpretation.
* **Bias Toward White Wins:** All models showed a notable disparity between Specificity (identifying White wins) and Sensitivity (identifying Black wins). For example, the k-NN model achieved 68.55% Specificity vs. 55.53% Sensitivity. This reinforces the conclusion that White's first-move advantage creates a more stable and predictable statistical signal.

## Relevant Observations and Interesting Findings
The Logistic Regression model was selected for the final dashboard due to its high accuracy and superior interpretability. It allows for the quantification of the mathematical "weight" of each predictor:

* **Primary Driver:** The rating difference (`rating_diff`) is the most powerful predictor (Estimate: 0.737, $p<2e-16$).
* **The "Super-GM Effect":** The `avg_rating` (mean skill level) is highly significant ($p=2.16e-06$). As the overall skill level of the players increases, the statistical advantage of playing with the White pieces becomes more pronounced. [Note: Super-GM is a term associated with top-level professional GM players with a FIDE rating > 2700, who perform dominantly over other top-level GM with a lower than 2700 FIDE rating].
* **Insignificant Factors:** Interestingly, both the number of moves and `total_time` failed to reach standard significance thresholds ($p > 0.05$). A noteworthy technical observation is that even when experimenting with the number of moves—a feature often considered a potential subtle data leak—it proved to be the noisiest and most irrelevant predictor in the analysis. This statistically confirms that the length of a match has no significant correlation with the final outcome of the game, as evidenced by its high p-value ($p=0.873$) in the logistic regression model.

# Final Conclusions
Although a 62.76% accuracy might seem modest for a binary classifier—especially considering the Highest Rating Heuristic performed nearly as well at 62.59%—this result highlights the theoretical "information ceiling" of pre-match chess metadata. The remaining ~37% of variance is likely attributed to 'in-game' human-error factors (blunders, time pressure, preparation, form) that cannot be captured by metadata alone. The theoretical ceiling of pre-match predictability is successfully reached.

Logistic Regression was selected because it inherently minimizes Log-Loss. This ensures that the 'Win-Favorite' indicator displayed in the dashboard is not merely an aesthetic figure, but a calibrated mathematical probability that reflects the actual competitive imbalance between players.

The project successfully bridges the gap between raw PGN game data and actionable statistical insights. By transforming high-level game data into a probabilistic tool, it is demonstrated that even in a sport as complex as chess, machine learning can reliably identify the "tilt" of the board before a single move is played.
