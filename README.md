# Olympics 1896–2016: Participation and Performance (Excel)

## Business problem
A sports organisation wants to understand how participation has changed, where medals are concentrated and whether hosting goes with better results.

## Dataset
[120 Years of Olympic History (Kaggle)](https://www.kaggle.com/datasets/heesoo37/120-years-of-olympic-history-athletes-and-results): 271,116 athlete-event rows. Data ends at Rio 2016.

## Questions
1. How has women's participation changed at the Summer Games?
2. How much have the Games grown?
3. Which countries have won the most Summer medals?
4. How has India performed?
5. Do host countries win a bigger share of medals when they host?

## Tools
Excel (COUNTIFS, IFERROR, tables, charts). Python (pandas, openpyxl) for cleaning and building the workbook, with AI assistance.

## Cleaning
- Removed exact duplicate rows, Art Competitions and the 1906 Intercalated Games (265,735 rows left).
- Counted each team medal once (18,534 country medals).
- Left missing age, height and weight blank.

## Key findings
- Women's share of Summer athletes rose from about 1.9% in 1900 to 45.0% in 2016.
- Summer athletes grew from 176 (1896) to 11,179 (2016), from 207 nations in 2016.
- USA leads with 2,512 Summer medals, followed by Russia (1,577) and Germany (1,351), using combined historical teams.
- India's best Games in this data was 2012, with 6 medals.
- Hockey accounts for 11 of India's 28 Summer medals in this data, including 8 gold medals.
- India's 11 medals from 2008 to 2016 came from wrestling, shooting, boxing and badminton, with none from hockey.
- In 16 of 17 Games from 1952 to 2016, the host's medal share was higher than at its previous Games. The exception was the USA in 1996.

## Recommendations
- Sports bodies: keep tracking women's share towards parity, sport by sport.
- India: study the sports behind the 2008–2016 medals before deciding where to invest.
- Host planners: expect a possible home advantage, but do not treat it as guaranteed.

## Limitations
The host comparison shows an association, not a cause. Boycotts (1980, 1984), changes in events and combined historical teams affect comparisons.

## Dashboard
![Dashboard](dashboard.png)
