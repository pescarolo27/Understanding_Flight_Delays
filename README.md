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
**Analysis III** assessed departure & arrival delays of flights across individual airports to gain an understanding in how punctual they were across the US in 2023, thus giving an interpretation of an airport's general operational efficiency. Whether flights are consistently ahead of schedule or late, both can be problematic when it comes to punctuality. Similarly to **Analysis II**, such information can be used by travelers, airlines, & airports in preparing for & fostering efficient & optimized trips, operations, & experiences.  
Of these 335,000-odd flights, there were 107 distinct airports. Aggregate statistics were compiled & evaluated to examine patterns in the delays of departures & arrivals across individual airports including the median, mean, standard deviation, & correlation.

##### Departures
There were only three airports from which the flights departed--Newark International Airport in Jew Jersey (EWR), John F Kennedy International Airport in New York (JFK), & La Guardia Airport in New York (LGA). These airports are within approximately 25 miles of each other. As such, it can be argued that their location & traffic volume are relatively similar, making for great comparisons in that their general proximity, location, population density, & traffic volume should be quite similar. In 2023, each airport saw more than 100,000 departures.

From analyses of departures from these airports, it was apparent that they were fairly similar with only slight differences. The average departure delay of each was between 10-15 minutes, whereas the typical delay (median) was between one to three minutes _ahead_ of schedule. In terms of consistency, departures were the most consistent when they departed from LGA, whereas those out of EWR were the least consistent albeit by small amounts.  
In looking at all of the metrics as a whole, flights that departed from JFK were slightly the most punctual & pleasant, whereas departures out of EWR were less so, potentially leading to less satisfaction.

Correlation was used to explore potential relationships between departure delays of each airport with other numerical variables in the dataset particularly flight distance & air time. Ultimately, this statistic revealed no meaningful relationships between these variables for either of the three airports.

##### Arrivals
105 unique airports were designated as the destination of flights in the data. Instead of evaluating each individually, the airports that were the most & least punctual in terms of how early or late flights generally arrived, as well as those whose delays were the most & least consistent, were retrieved & examined.

Of the representative airports with the most extreme arrival delays:
- Flights arriving to CAE (Columbia, South Carolina), OKC (Oklahoma City, Oklahoma), TUL (Tulsa, Oklahoma) were typically **delayed the most** across the US in 2023. These airports recorded between 107-327 arrivals in 2023.
- Flights arriving to TVC (Traverse City, Michigan), ILM (Wilmington, North Carolina), CRW (Charleston, West Virginia), & XNA (Bentonville, Arkansas) were typically the **furthest ahead** of schedule across the US in 2023. These airports recorded between 96-1,011 arrivals in 2023.

Of the representative airports with the most or least consistent arrival delays:
- Flights arriving to HNL (Honolulu, Hawaii), CAK (Akron, Ohio), BHM (Birmingham, Alabama), TVC (Traverse City, Michigan), & TUL (Tulsa, Oklahoma) were typically the **least consistent**. These airports recorded between 96-843 arrivals in 2023.
- Flights arriving to SNA (Santa Ana, California) were typically the **most consistent**. 819 arrivals were recorded here in 2023.

When it comes to the **most punctual** airports, 14 of the 105 airports, some of which are listed below, reported flights that typically arrived on time. Two airports recorded less than 250 arrivals (EYW saw 17, BZN saw 35).
- Overall, the airports in Albuquerque (ABQ), Oakland (OAK), George Bush International in Houston (IAH), San Diego (SAN), & West Palm Beach (PBI) were among the **most punctual & most consistent**. Conversely, the airports in Akron (CAK), Knoxville (TYS), Milwaukee (MKE), Manchester (MHT), & Providence (PVD) were among the **most punctual & least consistent**.

Again, correlation was used to search for meaningful relationships between typical arrival delays of airports & other numerical variables including flight distance & air time. Of airports that saw more than 100 arrivals in 2023, 11 of them had such a relationship, but the strongest one had a magnitude of only 0.40, which constitutes a small relationship.

**Arrival Delays & Population**  
Additional analyses were conducted between some of the more notable airports regarding their arrival delays & the populations of the areas they are in. By looking up the three-letter airport codes, the 2023 population of the metro area in which each airport resides in was obtained via the [United States Census Buereau](https://www.census.gov/data/tables/time-series/demo/popest/2020s-total-cities-and-towns.html).

The populations of the areas of the airports that were generally the most & least punctual were examined to determine whether they were an influential aspect when it comes to the punctuality of arrivals. Data was filtered to the airports with 100 or more flights & a typical arrival delay of either zero minutes or beyond three minutes. There were 17 such airports, 12 with a no typical arrival delay & five of more than three minutes. Each saw at least 107 arrivals in 2023.
- The **most representative & most punctual** airports: ABQ (Albuquerque, New Mexico), OAK (Oakland, California), PVD (Providence, Rhode Island), TYS (Knoxville, Tennessee), CAK (Akron, Ohio), MHT (Manchester, New Hampshire), HOU (Houston, Texas), MKE (Milwaukee, Wisconsin), SAN (San Diego, California), PBI (West Palm Beach, Florida), IAH (Houston, Texas), & SFO (San Francisco, California).
- The **most representative & least punctual** airports: XNA (Bentonville, Arkansas), CRW (Charleston, West Virginia), TUL (Tulsa, Oklahoma), OKC (Oklahoma City, Oklahoma), & CAE (Columbia, South Carolina).

Based on these analyses, there may be a small relationship between population & arrival delays among the most & least punctual airports observed in 2023. Of these 17 airports, those in the four-most populated areas saw arrivals that typically arrived on time during the year. Moreover, airports in seven of the eight most populated areas were among the most punctual in terms of arrivals.  
Furthermore, the two airports (of these 17) in the least populated areas were among the five least punctual airports; however, arrivals at these airports (XNA & CRW) were consistently ahead of schedule, which could be both beneficial & problematic for customers & airports in various respects. Additionally, the airports in three of the five least populated areas were among the least punctual in terms of arrivals including the second least punctual airport outright (CAE).

#### Analysis III - Recommendations
Ultimately, airlines & travelers will be more inclined to utilize airports that are more punctual, consistent, & experience fewer disruptions because they are more reliable & less volatile, thus leading to less stressful, more pleasant experiences. Regardless of the airport that airlines & travelers utilize, remaining diligent & aware of potential factors that can contribute to disruptions in airports & on flights should help them prepare for their respective experiences at airports & avoid disruptions to the best of their ability. If they are strongly motivated to utilize airports that are more consistent & more punctual, these findings might be relevant for them in terms of locating satisfactory settings.  
Moreover, for airlines & airports, consistently reflecting upon, evaluating, & refining their own systems & practices will help keep them competitive & ensure more pleasant, fluid experiences for all involved parties.

When it comes to departures, of the three airports with data, the differences in delays are fairly minimal. The clearest observation is that departure delays were the most troublesome for flights leaving from EWR, so airlines may prefer to depart from JFK or LGA instead if they desire the most prompt & punctual travel experiences. That being said, the minor differences may not be enough of an incentive for them to stop operating out of EWR. For airlines currently working with EWR, they (EWR itself) may benefit from evaluating their internal operations & systems & assessing what inconsistencies may be present between them & those of LGA & JFK, specifically when it comes to departures. In doing so, airlines that work with EWR could empower themselves to find insights & make changes to lessen disruptions & delays, thus leading to more pleasant experiences for all parties involved.

When it comes to arrivals, the diversity of airports in the dataset implies larger disparities in resources & capabilities. Smaller airports will not necessarily be able to compete with larger ones. As such, airlines & airports could instead focus on optimizing their own practices, systems, & equipment which will likely prove beneficial for them in avoiding flight delays & disruptions, thus leading to more satisfaction & stronger business outcomes. Moreover, keeping in mind their own logistical & infrastructural resources & challenges can help airlines & airports prepare for disruptions & establish problem-solving strategies when they occur. For example, airports in particularly concentrated locations might be more challenging for pilots to land at which can lead to longer arrival delays. In such cases, allowing for more flexibility & having backup strategies in case arrivals encounter problems may lead to fewer disruptions & less stressful situations. On another note, airlines & airports that operate in more populated areas might be more motivated to accumulate more resources & develop to an appropriate scale such that they can effectively handle expected levels of traffic.

In addition to the population data that was obtained, other variables could be incorporated into the analyses to further explore delay patterns across airports such as population density of the surrounding city/town, daily traffic that an airport handles, infrastructural aspects (i.e. the size of the airport, how many runways there are), & more.


### Analysis IV - Predicting Departure Delays of Flights
**Analysis IV** utilized machine learning methods to build a classification model that predicted whether flights would experience a delay of 15 minutes of more in their departure. Building such a model can be useful in uncovering deeper relationships between the many variables in the dataset, specifically those that relate to departure delays. In combination with the analyses & findings from **Analyses I-III**, results of this model can potentially establish additional credibility in the obtained insights & their validity.  
A random forest classification model was chosen because of its proficiency in handling large datasets whose variables are not linearly related. Hyperparameter tuning was performed using a random search cross-validation technique to try & elevate the predictive performance of the model.  
The feature variables that were utilized included:
- The month of the departure, the week, the day of the week, the day, the scheduled departure time, the scheduled arrival time, the airline, the origin & destination airports, the route (the specific origin-destination route), the air time, the flight distance, the scheduled departure hour, & the scheduled departure minute.

In the dataset itself, about 22% of the flights had such a delay (72,914 of 336,776).

The resulting model correctly predicted about 80% of the flights it was tested on as to whether they would experience a delay of 15 or more minutes at departure. That being said, a major obstacle with this model is that it only correctly predicted about 21% of the flights that did experience such a delay. While it was very strong in accurately predicting flights that weren't delayed to this extent (~ 98%), the ability to do the former at a stronger level would be preferable.  
To improve the predictive capabilities of this model, additional hyperparameter tuning could be done, but doing so would require more time & computational resources. Additionally, using different subsets of feature variables could improve predictive performance. Analyses of feature importances could help determine more effective subsets.


### Analysis V - Importances of Feature Variables
**Analysis V** evaluated the influence of variables utilized in the modeling process from **Analysis IV** & further explored their relationship with departure delays. Given the extent of analyses of this quantity performed in previous sections, this section focused more on assessing the relevance & impact of the feature variables involved in the modeling process when it came to predicting whether or not departures were delayed by 15 minutes or more.  
Additionally, a new predictive model was built that consolidated the most important variables from the modeling process in the hopes of producing a more powerful predictor. Through the analyses of the feature variables, a different subset of features was chosen & used to build a new classifier.

#### Feature Importance Analysis
The model built in **Analysis IV** & the importances of the predictor variables utilized were evaluated. Feature importances quantify how much each feature variable influenced a model's predictions. As such, they can provide an indication as to the most relevant factors when it comes to predicting whether departures will be delayed or not (in this case, by 15+ minutes). While they do not provide a direct quantification of the relationship between feature variables & departure delays, importances can provide an assessment as to their influence in the predictive process.  
Further exploration of relationships of features with stronger importances--specifically the day of the week & airline--was also done in this section to try & uncover deeper insights between them.

Through these analyses, it was determined that the scheduled departure time was the most influential variable in the modeling process. It was almost twice as important as any other feature variable. Other relatively influential variables included the week, the day (in a month), the day of the week, & the airline carrier. Ultimately, it appeared that the date & time of the departure was the most influential in terms of predicting whether or not a departure was delayed by 15 minutes or more.  
Previous analyses already explored some of these time-based variables ('hour', 'week') in regard to departure delays, the findings of which can be referenced in **Analyses I & II**. Regardless, additional evaluations were done examining departure delays in relation to the day of the week & airline. In particular, for each day/airline, the number & percentage of departures that experienced such a delay were obtained.

##### Day of the Week
Generally, somewhere between about 17% & 25% of flights each day of the week were delayed by 15 minutes or more. This proportion was the greatest on Tuesdays, Wednesdays, & Saturdays. There were appreciably less of these delays relative to the total number of departures on Thursdays than on any other day in the week (no other day reported less than 20%). Excluding Thursday, this proportion was the smallest on Sundays & Mondays.  
Ultimately, there isn't a general trend over time between the day of the week & whether there were 15-plus minute delays or not.

When considering what factors might be relevant in causing flight delays over the course of a week, they might relate to peoples' general habits throughout a week (i.e. most people work Mon-Fri & are off on Sat-Sun). Peoples' ways of life may impact factors relevant to flight delays such as traffic levels on different days of the week. Many people travel for work, but for those taking trips for vacation or to see family, they may wait until the weekend to travel after they finish work for the week.  
Additionally, it is possible that holidays in 2023 generally fell on certain days of the week. This could impact the number of people traveling & the number of people able to work at airports & on planes on specific days. This may be a contributing factor as to why Thursday reported considerably fewer departures than any other day in the week.

##### Airlines
When it comes to airlines, somewhere between roughly seven & 31% of flights per airline were delayed by 15 minutes or more in 2023. The airlines with the largest percentage of these delays relative to the number of flights they saw included ExpressJet Airlines, Frontier Airlines, Mesa Airlines, Southwest Airlines, & AirTran Airways. On the other hand, Hawaiian Airlines, US Airways, & Alaska Airlines flights saw 15-plus minute departure delays the least often relative to how many departures they had.

While the airlines with the greatest proportion of these delays were consistent with the most-significantly-delayed airlines (of departures) found in **Analysis I**, the same is not necessarily true for the inverse. Particularly, it was observed that Delta Airlines, Virgin America, & JetBlue Airways departures were typically the most punctual; however, when it comes to departure delays of 15 minutes or more, these airlines reported the 5th smallest, 6th smallest, & 9th smallest proportions as a function of the number of departures they had in 2023 (excluding SkyWest Airlines). Perhaps these airlines experienced departure delays that were mostly either longer (at least 15 minutes) or very short such that their typical departure time was still close to being on time.

With the data available, it is difficult to ascertain why certain airlines had more 15+ minute delays than others, but it could consist of the technologies certain airlines use, the resources airlines have at their disposal (e.g. number of employees, finances), the unique challenges certain airlines face, whether they operate in specific areas of the country where weather may be more prevalent, & other such factors.

#### Building More Models
A new classifier was built using the five most important feature variables found in the analyses of feature importances. Specifically, this new subset included the scheduled departure time, the week of the departure, the day in the month, the day of the week, & the airline carrier. By removing less meaningful variables & focusing on the most relevant ones, less noise will hopefully be introduced into the model, ideally resulting in greater predictive capabilities.  
Aside from the subset of predictor variables used, the modeling process was the same as in **Analysis IV**.

This new model produced a ROC AUC score of about 75.5% which was a few tenths higher than that of the first model. Additionally, this model had an overall accuracy of about 81%, another slight improvement compared to the previous model. In short, this new model was notably better at predicting flights that were delayed by 15 minutes or more (about 31% compared to 21% for the previous model), & slightly worse at predicting those that were not (about 95% compared to 98% for the previous model); however, the accuracy of the latter is still very strong.  
As such, it can be said that using a smaller subset of feature variables that were quantified as the most important was effective in producing a more accurate predictive model.

#### Analysis V - Recommendations
When it comes to predicting & evaluating delays in departures, the models developed indicate that the scheduled departure time, the week, the day of the month, & the day of the week are among the important most factors. As such, airlines will want to closely monitor these details to help them avoid disruptions & delays in their departures.

In regard to the new findings observed in this section, airlines could make use of the data indicating which days of the week were generally more disruptive as well as which airlines were more consistent in avoiding 15-plus minute delays. For instance, evaluating & adapting practices of airlines that experienced fewer of these delays, such as ExpressJet Airlines, Frontier Airlines, Mesa Airlines, Southwest Airlines, & AirTran Airways, might be beneficial for other airlines looking to avoid these disruptions & improve their own practices, systems, & competitiveness.  
Moreover, airlines could work with airports to diagnose why different days of the week seem to experience more of these delays than others. Such an undertaking could reveal whether they are due to factors within or beyond their control, information which could be used to make internal adjustments &/or improve preparedness.
