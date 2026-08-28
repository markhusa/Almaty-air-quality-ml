Air Quality Forecasting in Almaty Using Machine Learning (A Social Impact Case Study)



 Project Overview & Personal Motivation\
 
 I live in Almaty, Kazakhstan. Our city is surrounded by beautiful, majestic mountains, but during the winter, we face a severe environmental crisis: a dense, hazardous smog trapped by thermal inversion, caused by coal-fired power plants, residential heating, and heavy traffic. The annual concentrations of fine particulate matter (PM2.5) consistently exceed World Health Organization (WHO) safety guidelines by several times.
 I am 15 years old, and I wanted to use the power of Data Science and Machine Learning to tackle a critical issue in my community. The goal of this project is to build a reliable predictive pipeline that forecasts air pollution levels. This tool can help city residents and vulnerable groups (such as people with asthma or respiratory diseases) accurately plan their outdoor activities and protect their health.



Dataset & Features

The project is built on a large-scale time-series dataset exceeding 540,000 rows, containing historical air quality measurements collected across 146 environmental monitoring stations in Almaty over several years.
Features engineered and selected for training:month, day_of_week, hour — Temporal components extracted from timestamps to capture seasonal and daily cycles.
temperature — Local ambient temperature.
relativehumidity — Local relative humidity percentages.
pm25_lag1 — The concentration value exactly 1 hour prior (a time lag feature used to capture environmental inertia).
Target Variable:
pm25 — Real-world fine particulate matter concentration measured in micrograms per cubic meter (µg/m³).



Phase 1: Baseline Architecture (Linear Regression) & The Interpolation Trap

1. Handling Massive Missing Data
   The initial meteorological data contained over 2.5 million missing values (NaNs) due to sensor disconnects. In my first attempt, I applied linear interpolation combined with ffill/bfill to fill these gaps inside the       time-series, trying to preserve maximum dataset volume.
2. Preventing Data Leakage
   The data was split into training and testing sets (80/20) strictly based on chronology (shuffle=False). Utilizing standard random shuffling would have caused severe data leakage—allowing the model to "predict the past     using future data"—rendering the validation metrics completely meaningless.
3. Feature Scaling Framework
   I designed an experimental pipeline to evaluate how different scaling techniques affect a baseline Linear Regression model:
   StandardScaler
   MinMaxScaler
   RobustScaler



Phase 1 Result: Every single scaling configuration yielded the exact same baseline performance: a MAE of 26.02 µg/m³.
Why did this happen? Mathematically, Linear Regression simply adapts its internal weights to compensate for whatever scale the features have. Changing the scale doesn't change the underlying geometry of the predictive hyperplane. However, building this pipeline was a crucial engineering step to ensure modularity and prepare data for potential scale-sensitive architectures like Neural Networks.



Analytical Debugging: Finding the Sensor Glitch

When plotting the "Actual vs. Predicted" curves, I discovered an extreme anomaly: the model's red prediction line flattened into a geometric horizontal constant with a sudden vertical step. Investigating the raw target line (actual PM2.5), I found perfectly flat horizontal plateaus (e.g., sticking exactly at 38.00 µg/m³ for days).
The Insight: Real-world physical stations in Almaty had frozen or crashed, and my linear interpolation method filled those massive gaps with an artificial straight line. The linear model got completely confused by these "dead" patterns, found zero correlation between the frozen smog numbers and shifting weather, and gave up by outputting a safe, flat average line.



Phase 2: Upgrading to Random Forest & Strict Data Imputation (The Final Triumph)

   To fix the model and bring it to life, I drastically shifted my data-engineering and modeling strategies:
1. Strict Imputation (dropna): I completely abandoned interpolating massive gaps. Instead, the code dropped any timestamps where sensors glitched. The model was restricted to learning purely from 100% authentic, real-        world physical dynamics.
2. Algorithmic Upgrade: I swapped the constrained linear model for a robust tree ensemble—RandomForestRegressor—which excels at capturing highly non-linear feature interactions (such as the combined impact of temperature     drops, high humidity, and lagging trends).



 Final Experiment Results

 After deploying the clean data strategy and the Random Forest architecture, the evaluation metrics showed a massive breakthrough:
 StandardScaler -> MAE: 11.19 µg/m³ | Safe MAPE: 33.94%
 MinMaxScaler   -> MAE: 11.18 µg/m³ | Safe MAPE: 33.93%
 RobustScaler   -> MAE: 11.18 µg/m³ | Safe MAPE: 33.92%
 (The microscopic differences in the hundredths place between scalers are caused by the random subsampling of features during tree splits in scikit-learn, not the scale itself. Mathematically, Random Forest chooses splits based on greater-than/less-than relationships, making it completely invariant to feature scaling).
 The Victory: The Mean Absolute Error plummeted from 54.78 down to an impressive 11.18 µg/m³, while the relative error (Safe MAPE) stabilized at a very healthy 33.9%. The final plot confirmed the success: the red prediction curve fluidly and sharply tracked every real-world spikes, dips, and winter pollution peaks across Almaty.



  Key Takeaways & Lessons Learned

  1.The Ultimate Rule — "Garbage In, Garbage Out": This project proved that data cleaning and preprocessing dictate AI performance far more than algorithmic complexity. Artificially "saving" bad rows blinded the model,          while strictly removing corrupted sensor gaps completely brought it to life.
  2.Engineering Mindset Over Simple Code: True Data Science is not just about chasing high validation scores; it's about debugging anomalies. Spotting the flatlining sensors on a graph, diagnosing why a Random Forest fell       back on a time-step pattern, and refactoring the pipeline demonstrates an actual engineering workflow.
  3.Real-World Impact: The project practically proves that applied machine learning can be leveraged at any age to decode complex environmental data and create high-utility tools for local urban communities.
