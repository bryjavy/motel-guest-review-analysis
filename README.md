# Motel Guest Review Analysis

## Project overview
An analysis of three years of public Google reviews for Surf Beach Motel, prepared for the owner with the motel's permission. The motel is still rated highly but the latest 12 months are weaker than the year before. The project finds where guests lose stars, which problems the motel can fix cheaply, and what the reviews cannot explain.

## My role and use of AI
I collected the Google reviews for the owner. AI tools helped me clean and restructure the dataset and draft the report. [Confirm before publishing: state who read and coded the review topics, and who built the Power BI dashboard.]

## Tools and stack
Excel for the data model and Power BI for a three-page dashboard (Overview, Why Not 5 Stars, Fix List). The data has three linked tables for reviews, topic mentions and the reason a guest gave for not rating higher.

## Key results
- The data covers 209 reviews from 15 October 2023 to 10 October 2026 with an average rating of 4.33.
- The latest 12 months averaged 4.27 against 4.63 in the previous 12 months, even though reviews rose from 71 to 81. The five-star share fell from 73.2% to 55.6% and reviews of 1 to 3 stars rose from 4 to 12.
- 44 of the 159 written reviews raise a problem. 27 of them name something that is low effort and within the owner's control, such as room checks, restocking, staff handling and routine repairs.
- 58 of the 141 star points lost (41%) come from reviews that give no reason, so part of the picture is invisible.
- Owner replies rose from 3 of 71 reviews to 66 of 81.

## How to navigate
- `report/Surf_Beach_Motel_Guest_Feedback_Review.pdf` is the plain-language findings report.
- `dashboard/` holds screenshots of the three Power BI pages.
- `data/summary_tables.xlsx` holds the aggregated tables behind the dashboard.

## Method and limits
These are patterns in public reviews and do not prove why the rating changed. Only 9, 7 and 7 written reviews sit at 1, 2 and 3 stars, so one review moves a percentage by 11 to 14 points. One review can mention several topics, so topic counts overlap. Praise tagging for 4 and 5-star reviews was keyword-assisted, so praise counts are approximate. Reviewers post by choice and may not represent all guests.

## Data
The raw review file is not included because it contains reviewer names and verbatim review text.
