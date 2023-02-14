Our model will utilize data including affordability, profitability, consumer market, efficiency, total production/time to produce, reliability, recession/inflation, and over-saturation. 


To define affordability we will rate each company's cheapest model and evaluate its lease for each tax bracket's monthly income. The monthly payment is calculated using a 15% down payment (We are assuming the consumer has saved up) and a loan term of 60 months. If the payment is less than 15% of the consumer's monthly income, it would be deemed affordable. The statistic will be on a scale of 1-7, 7 meaning it is affordable for all tax brackets and 1 meaning it is only feasible for those in the highest bracket.

The monthly budget per tax bracket has been calculated as:

(15 percent of monthly income) <br />
856.25 * .15 = $128.44 <br />
3481.25 * .15 = $522.19 <br />
7422.92 * .15 = $1113.44 <br />
14170.83 * .15 = $2125.62 <br />
17995.83 * .15 = $2699.37 <br />
44916.67 * .15 = $6737.50 <br />
50000 * .15 = $7500 <br />



Our original approach was to use some sort of linear regression model, however, if you look at our notebook's heat map, the correlations are not strong enough to use said model. Instead, we used a random forest classification model with profitability indicating a 1 (profitable) or 0 (not profitable).
