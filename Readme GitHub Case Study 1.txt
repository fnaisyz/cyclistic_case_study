📌 Project Background

Cyclistic Bike-Share, launched in 2016, is a premier bike-share program based in Chicago featuring a geotracked fleet of 5,824 bicycles operating across 692 stations.


While historical growth relied on building broad consumer awareness through flexible single-ride and full-day passess, financial analysis indicates that long-term profitability depends on maximizing annual memberships. The primary challenge is converting existing single-pass “casual riders”  into annual “Cyclistic members”. This case study analyzes historical trip data to uncover critical behavioral insights that will optimize Cyclistic’s marketing strategy and drive membership conversions.


Insights and recommendations are provided on the following key areas:

* Rider Behavioral Trends : Evaluation of historical bike trip patterns, focusing on trip duration (ride length), frequency, and daily volume distribution across weekdays versus weekends.
* Customer Segmentation Analysis: Comparative assessment of annual members versus casual riders to understand key operational differences in user intent (commuting vs leisure)
* Membership Loyalty Conversion : Strategic evaluation of conversion triggers, identifying optimal marketing timing and geographic high-traffic stations to transition casual users into annual subscribers.
* Temporal & Seasonal Usage Patterns: Analysis of peak riding hours and quarterly seasonal shifts to maximize targeted ads spend ROI.


An interactive PowerBI dashboard can be downloaded here.


The Python code utilized to inspect and perform data quality checks with clean, organize and prepare data for the dashboard can be found here.
📊 Data Structure & Initial Checks


Cyclistic’s customers database structure as seen below consists of two tables : Divvy_Trips_2019_Q1 with a total row of 365,069 records and Divvy_Trips_2020_Q1 with a total row of 426,887 records.


  

Prior to beginning the analysis, a variety of checks were conducted for quality control and familiarization with the datasets.


🎯 Executive Summary 




  



Overview of Findings
Over the observed first quarters of 2019 and 2020, Cyclistic demonstrated strong business momentum, achieving a 15.90% Year-over-Year (YoY) increase in total ride volume. Across both quarters, the system recorded 788.2K total rides.
A detailed customer segmentation analysis reveals a clear usage split: annual members account for 91.39% of total ride volume, whereas casual riders represent 8.61%. These findings provide a concrete behavioral baseline to design targeted marketing strategies aimed at converting high-value casual riders into annual subscribers.
The Cyclistic Executive Dashboard here provides an interactive overview of key metrics, user trends, and station distribution.
  

  



Rider Behavioral Trends


* Casual riders exhibited significantly longer trip durations, averaging 140 minutes on Thursdays, 100 minutes on Fridays, and approximately 80 minutes across weekends. This indicates that casual trip lengths are 6 to 8 times longer than those of annual members.
* Annual members demonstrated highly consistent, short-duration trip patterns, consistently averaging under 20 minutes per ride even on weekends. Specifically, member ride lengths averaged 11–12 minutes during weekdays and increased slightly to 15–17 minutes on weekends.


  

  



Customer Segmentation Analysis


* Annual members predominantly utilize the service on weekdays, reaching peak volume on Tuesdays at over 120,000 rides. Weekend usage drops by half to approximately 60,000 rides, confirming that members dominate weekday traffic.
* Casual rider volume peaks on weekends, recording nearly 20,000 rides on Sunday and 15,000 on Saturday. Conversely, casual activity drops below 10,000 rides per day during the Monday–Friday workweek.
  

  

Membership Loyalty Conversion


* Member activity concentrates heavily around commercial and transit hubs, with Canal St & Adams St, Clinton St & Washington Blvd, and Clinton St & Madison St serving as the top start and end stations (recording 120,000 to 160,000 rides).
* Casual riders cluster around recreational and waterfront locations, with Streeter Dr & Grand Ave and Lake Shore Dr & Monroe St serving as their primary origin and destination hubs (recording between 2,000 and 4,000 rides).








  
  



Temporal & Seasonal Usage Patterns


* Member usage displays dual peak commute hours: a morning peak at 8:00 AM (80,000 rides) and an evening peak at 5:00 PM (100,000 rides). A secondary midday volume of approximately 40,000 rides occurs between 11:00 AM and 2:00 PM. 
* Casual rider traffic steadily builds during afternoon leisure hours (12:00 PM to 5:00 PM), peaking between 5,000 and 7,000 rides before tapering off toward midnight. Overall casual volume during these hours remains less than one-third of total member volume. 




Based on the uncovered insights, the following recommendations have been provided: 


* Segment marketing strategies by rider intent. With casual riders representing 8.61% of total trips and exhibiting extended weekend usage, while annual members account for 91.39% of volume primarily driven by short weekday commutes, marketing campaigns should avoid positioning memberships purely as a daily commuting tool.
* Optimize digital ad schedule for peak weekend usage. Given that casual rider traffic surges from Thursday through Sunday—peaking at nearly 20,000 rides on Sunday—concentrate digital ad spend (social media and geofenced mobile campaigns) specifically between Thursday afternoon and Sunday evening to maximize impression efficiency.
* Position annual memberships as a duration-based cost-savings tool. Because casual riders keep bicycles 6 to 8 times longer (80–140 minutes) than annual members (11–17 minutes), marketing messaging should highlight how quickly single-ride pass fees accumulate compared to a flat annual rate.
* Deploy targeted physical and promotional branding at high-traffic casual hubs. Since casual riders cluster heavily at recreational and waterfront locations such as Streeter Dr & Grand Ave and Lake Shore Dr & Monroe St, place scannable QR-code displays or brand ambassadors at these stations offering instant in-app membership upgrade discounts.
* Introduce off-peak and weekend-focused membership tiers. To effectively convert recreational users, launch "Leisure Member" promotions or afternoon-focused membership tiers that highlight benefits like unlimited 60-minute weekend rides, capturing value during the steady midday usage ramp-up (12 PM–5 PM).