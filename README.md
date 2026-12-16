# **DO FED RATE CHANGES PREDICT UNITED STATES INFLATION AND UNEMPLOYMENT?**



A data analysis project using US data since 1990 from FRED (Federal Reserve Economic Data), built with Python, SQL and Power BI.



###### **Question:** When the US Federal Reserve changes interest rates, what happens to inflation and unemployment, and how long does it take?





### **Headline Finding**



I looked at more than 35 years of US data to see whether Fed rate changes predict later inflation. Didn't find any reliable evidence that they do. Most of the evidence comes from the Fed reacting to the economy, not from rates changing it. Results also depend heavily on a few episodes, especially 2022-23.



Rate changes and inflation do move together in the same month and the next month. I think that is mostly the Fed responding to what the economy is already doing, not the rates causing it. After two months, the link is too weak to separate from chance (coincidence).



I also ran a regression for inflation six months ahead. The rate change coefficient was 0.12 with a p-value of 0.10, so it isn't reliable. The results also lean a lot toward certain periods, especially 2022-23.





### **Data**



All series come from FRED (Federal Reserve Economic Data), covering 1990 to 2026:



|**SERIES**|**FRED CODE**|**FREQUENCY**|
|-|-|-|
|Federal Funds Rate|FEDFUNDS|Monthly|
|Consumer Price Index|CPIAUCSL|Monthly|
|Unemployment Rate|UNRATE|Monthly|
|Real GDP|GDPC!|Quarterly|





### **Method**



1. **Cleaning Pandas:** merged the series into monthly and quarterly tables. October 2025 CPI and unemployment were missing and were filled by linear interpolation. Flag columns mark those rows.
2. **SQL Analysis (SQLite):** classified each month as cut, hike or hold, using a ± 0.10 change in the funds rate as a threshold, and compared inflation and unemployment across those groups.
3. **Modelling (Python):** calculated lagged correlations from 0 to 24 months and ran a regression of inflation six months ahead on the rate change and current inflation. Correlations are judged against a noise band of 2/√n (about ±0.095 for roughly 440 monthly observations). A correlation inside the band can't be told apart from coincidence.
4. **Dashboard (Power BI):** a timeline of the three series with six marked episodes, and a chart of the lag correlations.





### **Dashboard**



The Power BI report has two pages. The first shows the Fed rate, inflation and unemployment over time, with six episodes marked.



!\[Timeline of the Fed rate, inflation and unemployment](powerbi/screenshots/timeline.png)



The second shows how strongly rate changes correlate with later inflation and unemployment changes, with the noise band drawn as dashed lines.



!\[lag correlations](powerbi/screenshots/lag\_analysis.png)





### **Limitations**



###### **Reverse Causality**

The Fed changes rates in response to inflation and unemployment, so a correlation between them does not show that rates caused the change.



###### **Uncontrollable Forces**

Oil Prices, supply shocks and the pandemic all affected inflation and are NOT in the model.



###### **Zero lower bound and Quantitative easing**

For long stretches (2009-15, 2020-21), the rate sat near zero, and the Fed used other tools such as buying bonds (Quantitative easing).



###### **FEDFUNDS is a monthly average**

One rate decision can be split across two months, which may blur the timing.



###### **The hikes/cuts/hold threshold is a judgement call**

I used ±0.10; a different cutoff could change which months are classified as cuts or hikes.



###### **Interpolated values**

October 2025 CPI and unemployment were filled in by interpolation. There are flag columns to mark them.



###### **GDP is quarterly and ends in 2026-Q2**

It does not line up month by month with the other series.



###### **Observations are not independent**

Neighbouring months overlap and rate changes cluster in a few episodes, so the noise value is approximate and p-values are likely too optimistic.





### **Code**



**notebooks/01\_cleaning\_and\_sql.ipynb** (cleaning and sql)



**notebooks/02\_modelling.ipynb** (correlations and regressions)





### **Tools**



Python (Pandas), SQLite, Power BI.

