# Understanding Flight Delays (Python)

**Background:** You work for a major airline operating flights across the United States. Flight delays are a significant challenge for both the airline and passengers, causing disruptions, financial losses, and dissatisfaction. As part of the airline's data analytics team, your goal is to analyze historical flight data to uncover delay patterns, identify operational inefficiencies, and predict delays before they occur.  
By identifying delay patterns, predicting delays, and uncovering the factors that contribute most to delays, you'll be able to assist in driving operational efficiency and enhancing the overall passenger experience. Your insights will help the airline make data-driven decisions to optimize scheduling, improve on-time performance, and enhance passenger satisfaction.

**The Data:** Two datasets were provided & used. `flights.csv` includes various details of over 330,000 flights that took place in 2023, & `airline_carrier _codes.csv` contains some metadata concerning the full name of an airline. They can be linked using the airline company codes.  
A couple of external sites were used to compile additional contextual information, specifically the full names of airports & metro-area populations from 2023. The exact sources can be found in the **Sources** section at the end of the project.

This project, completed in April, 2025, was part of a competition on _DataCamp_. The .ipynb file is about 59 MB which is greater than the allowed file size in GitHub. Instead, a .html file was uploaded. Moreover, the main dataset, which can be accessed [here](https://www.kaggle.com/datasets/mahoora00135/flights/data) was also too large to be stored on GitHub.  
Given the length of the analyses in the project, the summary below is relatively brief. For a more extensive summary of the findings & recommendations, reference the full project file.

---------------------------------------------------------------------------------------------------------------------------------------------------------

## Brief Summary
This project analyzed over 335,000 flights across the US in 2023. In particular, the analyses explored ....
**NEED TO ADD STUFF FROM PARTS IV, V**

### Preprocessing
Before analyses began, some important preprocessing steps needed to be taken. Of the simpler ones, some data types were altered, additional variables were created, & the two datasets were merged using airline carrier codes.

The most challenging step involved handling missing data. There were six variables (of 19) that had between 2,500-9,500 missing values. In short, these missing data points were excluded from subsequent analyses for a couple of reasons. Firstly, this was only acceptable because these flights with missing data accounted for approximately three percent of the dataset (9,430 flights) which is less than the typical five-percent threshold granted for this solution. Secondly, the nature of these variables with missing data made it challenging to impute for because most of them were directly related to at least one other one. More specifically, five of them had to do with departure & arrival times & delays in addition to air time. While some of the delays were calculable with the available data, the inherent relationships between these variables & the fact that the scheduled departure & arrival times were all non-missing proved challenging in finding some method that could reasonably obtain departure times & arrival times whilst preserving these relationships & general consistency.
- As an example, imputing the departure & arrival times with aggregate metrics (i.e. the mean, median) would potentially disturb such relationships. If the average departure time (which was about 1:50 PM) was used to impute the departure time for a plane that was scheduled to depart at 6:00 AM or 6:00 PM, it would not be considered a logical value. Consequently, it would lead to extreme delay & air-time quantities, regardless if these were calculable.

At the time of this project, an understanding of more sophisticated imputation techniques was lacking. If a different solution were to be applied now, an imputation algorithm, like a KNN imputer, could be more effective in finding optimal values for these variables whilst preserving these inherent relationships, particularly the departure & arrival times. Such methods could take into account the non-missing values of other variables (specifically the scheduled departure & arrival times) & their relationships & use them to impute actual times.


### Analysis I - Departure, Arrival Times & Delays by Airline
**Analysis I** explored patterns in departure & arrival times & delays across different airlines to assess which were more consistent, more punctual, & therefore more appealing for customers & airports to work with. These analyses were evaluated on a monthly basis to establish a deeper understanding in the typical lengths of delays for different airlines.  
For 15 of the 16 unique airlines, each had a representative number of data points for the purposes of the analyses. The SkyWest Airlines only reported 32 flights over these 12 months. As such, this airline was not included in the discussions & conclusions of this section.

##### Departures
In regard to monthly departures by airline carrier:
- Frontier Airlines, AirTran Airways, Mesa Airlines, & Southwest Airlines reported the most significant delays (late) on a monthly basis in 2023. Further, Alaska Airlines, Delta Airlines, Envoy Air, American Airlines, Hawaiian Airlines, & US Airways reported flights that were most significantly _ahead_ of schedule on a monthly basis in 2023.
- On a monthly basis, Delta Airlines, Virgin America, & JetBlue Airways departures were the **most punctual** of the 15 airlines. ExpressJet Airlines, Endeavor Air, Envoy Air, & American Airlines departures were also fairly punctual throughout most of the year.
- Southwest Airlines flights typically departed on time in more months than any other airline (five). ExpressJet Airlines & Virgin America fights typically departed on time in three months of 2023.
- Departures were generally the most punctual in the first four months of the year. Airlines were also fairly punctual in May, July, & December. Conversely, they were generally the least punctual in June, September, October, & November.

##### Arrivals
In regard to monthly arrivals by airline carrier:
- Frontier Airlines, AirTran Airways, & Mesa Airlines reported the most significant delays (late) on a monthly basis in 2023. Further, Alaska Airlines, American Airlines, Hawaiian Airlines, & Virgin America reported flights that were most significantly _ahead_ of schedule on a monthly basis in 2023.
- On a monthly basis, Envoy Air arrivals were the **most punctual** of the 15 airlines. ExpressJet Airlines, Southwest Airlines, US Airways, & JetBlue Airways arrivals were also fairly punctual throughout most half of the year.
- ExpressJet Airlines flights typically arrived on time in more months than any other airline (three). AirTran Airways flights typically arrived on time in two months of 2023. No other airline saw this consistency in more than one month of the year.
- Arrivals were generally the most punctual in January, June, July, & December. Conversely, they were generally the least punctual in March, May, October, & November.

#### Analysis I - Recommendations
Generally, greater punctuality & consistency in flights are more desirable for travelers & airports. For an airline, these findings can be valuable in that they can be used to learn & adapt methods that could enable the experiences of travelers & airports, leading to more fruitful business outcomes. With this data, airlines can reflect on which were observed to be the most punctual & consistent. The practices & systems utilized by these more efficient airlines could be adapted by other airlines in the hopes that they might improve their own operational efficiencies & business metrics. Moreover, it would be useful for airlines to study trends in the flights of others for the purposes of continuing to develop, innovate, & optimize their own practices & gain a competitive edge. For instance, Southwest Airlines flights typically departed on time in five months in 2023. What methods & techniques did they utilize to achieve this?  
Ultimately, airlines with greater punctuality & consistency in their flights are more likely to develop a fonder reputation among airports & travelers, thus leading to stronger returns in terms of business outcomes & customer experiences.

On another note, airlines might want to keep their own capabilities in mind when it comes to the resources they have access to & what limitations they might face. For example, airlines that operate flights in unique regions might not benefit from reviewing or adopting practices of airlines that operate at broader levels. As such, learning from & refining methods of the most similar airlines might be more beneficial.


### Analysis II - Flight Delays by Month, Week, Hour
..
