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

##### Arrivals
In regard to monthly arrivals by airline carrier:
- Frontier Airlines, AirTran Airways, & Mesa Airlines reported the most significant delays (late) on a monthly basis in 2023. Further, Alaska Airlines, American Airlines, Hawaiian Airlines, & Virgin America reported flights that were most significantly _ahead_ of schedule on a monthly basis in 2023.
- On a monthly basis, Envoy Air arrivals were the **most punctual** of the 15 airlines. ExpressJet Airlines, Southwest Airlines, US Airways, & JetBlue Airways arrivals were also fairly punctual throughout most half of the year.
- ExpressJet Airlines flights typically arrived on time in more months than any other airline (three). AirTran Airways flights typically arrived on time in two months of 2023. No other airline saw this consistency in more than one month of the year.

#### Analysis I - Recommendations
Generally, greater punctuality & consistency in flights are more desirable for travelers & airports. For an airline, these findings can be valuable in that they can be used to learn & adapt methods that could enable the experiences of travelers & airports, leading to more fruitful business outcomes. With this data, airlines can reflect on which were observed to be the most punctual & consistent. The practices & systems utilized by these more efficient airlines could be adapted by other airlines in the hopes that they might improve their own operational efficiencies & business metrics. Moreover, it would be useful for airlines to study trends in the flights of others for the purposes of continuing to develop, innovate, & optimize their own practices & gain a competitive edge. For instance, Southwest Airlines flights typically departed on time in five months in 2023. What methods & techniques did they utilize to achieve this?  
Ultimately, airlines with greater punctuality & consistency in their flights are more likely to develop a fonder reputation among airports & travelers, thus leading to stronger returns in terms of business outcomes & customer experiences.

On another note, airlines might want to keep their own capabilities in mind when it comes to the resources they have access to & what limitations they might face. For example, airlines that operate flights in unique regions might not benefit from reviewing or adopting practices of airlines that operate at broader levels. As such, learning from & refining methods of the most similar airlines might be more beneficial.


### Analysis II - Flight Delays by Month, Week, Hour
**Analysis II** examined departure & arrival delays of flights across multiple increments of time including by month, week, & hour. Data was aggregated both at an overall level & by airline carrier to look for general patterns & distinct, sometimes extreme instances. Through these analyses, an understanding in how flight patterns typically operate across different intervals of time can be retrieved, information with which can be used by travelers, airlines, & airports in preparing for efficient & optimized trips, operations, & experiences.  
As was done in **Analysis I**, flights from SkyWest Airlines were excluded because there were so few of them.

##### Monthly
It was hypothesized that peoples' activity patterns, holidays, & weather are relevant factors concerning delays in flights at a monthly level. After consideration of these factors, it was surmised that delays in flights might be the most problematic between mid-November & mid-January.

Findings from **Analysis I**, which examined departure & arrival delays across airlines on a monthly level, were referenced & used here. Across the 15 airlines that were evaluated, the following was observed regarding departure & arrival delays.
- Departures were generally the most punctual in the first four months of the year, & they were also fairly punctual in May, July, & December. Conversely, they were generally the least punctual in June, September, October, & November.
- Arrivals were generally the most punctual in January, June, July, & December. Conversely, they were generally the least punctual in March, May, October, & November.

Based on these observations, airports seemed to be generally effective in deploying methods & resources to combat the aforementioned factors given that flights were generally more punctual in July, December, & January.

##### Weekly
Similar factors described at the monthly level would also be reasonably relevant on a weekly basis. This increment would theoretically allow for a greater degree of specificity than in the monthly analyses. In the data, there were 52 weeks of data.

In terms of **departures**, it appeared that weeks 10, 26, 28, 29, 49, 51 struggled the most with flights departing on time, particularly weeks 26 & 51. Week 10 is the second week in March, weeks 26-29 span late June & early July, & weeks 49-51 are the weeks leading into Christmas.  
These latter two periods generally encompass summer break for students & the holiday season in which people are often traveling for vacation, returning home from school, &/or visiting family. As such, airports generally receive more traffic which may lead to more disruptions & delays, as observed here. Additionally, weather may play a factor especially during weeks 49 & 51. More extreme conditions, whether it's hotter temperatures or cold, windy, precipitous weather, could also contribute to more flight delays.

In terms of **arrivals**, it appeared that weeks 16, 24, 26, 29, 32, 49, 50, & 51 struggled the most with flights arriving on time, particularly weeks 26 & 49. Week 16 is mid-April, weeks 24-32 span mid-June into mid-August, & weeks 49-51 are the weeks leading into Christmas. As described previously, observing more delays in weeks 24-32 & 49-51 is reasonable because people have more of a reason to travel more during these times of the year.

##### Hourly
At an hourly level, flight-delay data is more likely to be impacted by daily trends & unforeseen circumstances like temporary technological problems or mechanical issues. On another note, departures earlier on in the day are less likely to be bogged down by previous flights & delays because less flights have happened. After consideration of these aspects, it was inferred that delays on an hourly level would be most prominent around mid-day & into the late afternoon or early evening. Moreover, delays in departures would precede those of arrivals slightly because the latter necessitate the former.  
To focus on the most representative data, instances in which there were fewer than five scheduled departures/arrivals for a specific airline during a particular hour were excluded from the analyses.

In terms of **departures**, it appeared that during a typical day, airlines generally experienced departure delays most often between 1 pm & 11 pm, particularly between 5 pm & 10 pm. Fortunately, these delays usually did not exceed ten minutes, but a few airlines were definitely more prone to delays than others.  
As described previously, flights are more likely to experience delays later in the day because planes are often used in subsequent flights. If a disruption occurs in a plane's first flight of the day, then it is likely to impact every following flight it has. On top of this, more flights are scheduled as more people go about their day, & so these factors can snowball with one another & potentially lead to greater numbers of disruptions & delays. These reasonings may be relevant in why departure delays appeared to have occurred more often towards the late afternoon & early evening.

In terms of **arrivals**, it appeared that during a typical day, airlines generally experienced arrival delays most often between midnight & 3 am & 5-8 pm, particularly between 12-3 am & 7 pm. Generally, these delays did not usually exceed 15 minutes, but a few airlines were definitely more prone to lengthy delays than others.  
As was discussed with departures, observing more delays later in the day is logical because disruptions tend to result in more disruptions as more people go about their day & more flights, that are usually dependent on others, take place.

#### Analysis II - Recommendations
The three time levels analyzed in **Analysis II** encounter their own challenges when it comes to flights departing & arriving on time. Keeping relevant factors in mind that can contribute to disruptions in air travel across all of them can help airports, airlines, & travelers prepare for their respective experiences at airports & avoid such disruptions to the best of their ability.  

Across longer periods (monthly & weekly), airlines & airports could allocate more resources & personnel at times when traffic & air travel is expected to be busier. This deployment of additional resources would be useful in keeping flights efficient & on track, thus leading to fewer disruptions & more pleasant experiences for all sides. Moreover, they might be more effective at handling problems that arise on a daily basis when they are greater in number.

When it comes to addressing delays on a daily basis, given that the problems mentioned are more volatile, it can make preventing them more challenging. As such, a more optimal solution might involve development & working to ensure that crucial systems, equipment, & employees are effectively refined, well-maintained, & trained such that airlines & airports will be best prepared to handle these kinds of problems when they occur. Having more robust business strategies, systems, & equipment will help lessen delays & disruptions that could arise from problems like technological complications & mechanical issues.  
On another note, another potential solution that could be utilized to combat hourly delays might be to allow some additional time in between arrivals & departures later in the day in anticipation of earlier delays; however, this could result in less flights, less customers, & less income which some airlines & airports may not be able to afford.


### Analysis III - Flight Punctuality by Airport
...
