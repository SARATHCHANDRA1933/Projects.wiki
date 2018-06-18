
Rochester Institute of Technology


Accuracy of Hack Forecast


Karn Mishra, Sarath Tumuluri, and Emily Imbruglio
ISEE 682 Lean Six Sigma Fundamentals
Patricia Cyr


Executive Summary 

Our Lean Six Sigma Fundamentals project members were Karn Mishra, Sarath Tumuluri, and Emily Imbruglio. This problem was brought to our attention by Sarath; it has been an ongoing issue for his workplace for about two years. The accuracy of forecasts is crucial for the organization to predict, and ideally set up blocks, for malware attempts. However, the previously established forecasting method requires a lot of data to train the algorithm for a prediction, and currently, the prediction ability is highly inaccurate. In an effort to deal with this issue, we have decided to focus on the forecasting method for hacks targeting American banks.

When we first took on this project, we believed there were a few different metrics we could rate our project’s success on improving. These include, with regards to our goal, to shorten the number of days needed to train the data, increase the forecast accuracy within fourteen days, and to improve the ratio of attacks detected versus those that are not detected. As the project unfolded, we realized these were very ambitious goals and decided to redefine our goal: to determine the variables to create the most accurate forecast. 

After following the DMAIC process, we found the variables with the greatest effect on forecast accuracy were number of days before the prediction is made, number of days that go into “training” the software, whether or not data is missing for the day we are looking at, and method of forecast. We concluded that the ideal combination, which yielded the highest corresponding forecasting accuracy, consisted of  the following: 6 months of training data, 11 to 22 days before the prediction is made, all missing data being determined, and using ARIMA to forecast.

The tools we found to be most useful were: SIPOC, process flow diagram, 5Ys, prioritization matrix, univariate analysis, brainstorming, and design of experiments. 

In the future, we would urge Sarath’s company to make use of the variables we found to be the most statistically significant. We also recommend that they run the model for up to 4 years, once every six months, to determine a feasible target range for accurate forecasts. Additionally, the organization should work towards increasing forecast accuracy further by defining more accurate specification limits by standardizing the process, and testing the variables we found. 











Define 

Once our group was chosen, our sponsor was appointed, and our problem was defined, we decided to limit our scope to attacks on banks throughout the United States. Our metrics, as discussed in the executive summary, started out far too broad and were later brought to a more specific goal of finding the factors that most significantly impact forecast accuracy. 
	
This goal was accomplished by first understanding the process and what exactly was expected of us; we were not to recode the forecast algorithm. Only determine what variables need to go into it for an accurate forecast. This was aided by SIPOC and a process flow chart. Within our define phase, we narrowed in on what is necessary to find in each subsequent step. To really find the best variables for an accurate forecast, we had to do the following: find the factors most likely to affect forecast accuracy, which of the factors have the biggest difference, at what levels, and finally a baseline accuracy level as well as a key response variable for comparison. 

Stakeholder analysis, value stream map, Kano model, etc associated with Define were not well placed with our problem statement as there is no tangible product, or “process” of production necessarily. A process flow diagram (see Appendix A) and SIPOC were found to be the most useful, as well as brainstorming items needed in later steps. 




Measure

In the measure phase, once we extracted the critical metrics from Hackmageddon, we were able to determine the current baseline of the forecasting algorithm. The current system forecasts uses Hackmageddon data that is available (6 months) for 14 to 25 days in advance, using the ARIMA forecasting method at a Root Mean Squared Error (RMSE) value of “2.12”. (We will discuss RMSE in further detail in the Analyze section)

The input to the forecasting system is a series of “counts”, so we were able to make use of the average number of attacks that occurred in each month to understand if there is a pattern. The histogram shown in Appendix B plots the average number of attacks per month for each month in 2016. We can see that, on an average, more than 1 attack happened in each month when missing data was imputed with the data collected.

The key takeaway from this phase was that our current baseline is nowhere near as accurate as desired. We need to investigate the variables and determine which variable have a statistically significant impact on the accuracy of this forecast. 



Analyze

We used 5Ys to identify the root causes of the system’s underperformance (see Appendix C). This aided us in concluding that the amount of training data and missing points determination were the key reasons for the underperformance of the system. 

As the main objective of the experiment is based on improving the accuracy of the forecast, we found the best representative response variable would be Root Mean Squared Error (RMSE). This measures the mean squared difference between the actual and predicted for 11 observations (as the current system always generates forecasts for 11 days). RMSE has some good properties in regards to our purpose, such as penalising the greater differences, generating absolute values (all positive) for comparison, and it’s a sufficient statistic for Gaussian distribution.

The baseline, as found in the Measure phase, was 2.12. This value is extremely high considering the ideal RMSE is 0.00 for our purposes. While a RMSE value of 0 is practically unattainable, the lower the RMSE the better.

We made use of the following tools for the Analyze phase: brainstorming, a prioritization matrix, and univariate analysis. We decided to look more into the effects of the amount of training data, method used for prediction, effect of missing data points, days ahead forecast, number of days before the prediction is made, and the value of lambda in an effort to determine what conditions to run the algorithm to minimize the Root Mean Squared Value. 



Improve

We initially attempted to run a hypothesis test where the null hypothesis was that the regression variables have an impact on the response, the response being the value of RMSE. The test determined that we should reject the null hypothesis; we did not have enough evidence to suggest the factors do not influence the response. 

We then tried Design of Experiments (DOE) to find the influence of the variables on the RMSE. The DOE was a full factorial design which was chosen as an experimental design for the current experiment.  The statistical conclusion drawn by conducting design of experiments can be seen below:

When training data is ran under the following conditions:
Training Data Requirement: 6 months
Days ahead forecast: 11 to 22 days
Method of forecast: ARIMA
Missing data: Determined
This results in the least possible RMSE. The final RMSE range was [0.88, 1.11] and mean of 0.99 at alpha value of 0.05 and confidence interval of 95%. 

These results are in line with the project objective of minimizing the RMSE (Response). 

*It is worth noting that the normality assumptions of the regression model were not completely met by the current model but if we assume that there are met then we can improve the process by minimising the root mean squared error.





Control

In an ideal world, we would implement our solutions and our forecasting accuracy would be 100%. While that kind of accuracy may never be attainable, determining specification limits and developing a feasible target range for forecasting accuracy with this model is not only feasible, it is necessary. To this end, we recommend conducting this experiment several times, running it under the conditions that we have specified, and determining the validity of our conclusions. If running the algorithm under our specified conditions consistently correspond to a higher forecasting accuracy, the company can begin to develop the appropriate specifications which will then be utilized in Statistical Process Control. 

Statistical Process Control (SPC) enables us to evaluate the stability of our process. Once we have established the validity of running the algorithm under the conditions we have specified, which we estimate will take anywhere from 6 to 12 months worth of training data in order to accomplish, we can begin to make use of control charts and SPC. Due to the fact that we are working with continuous data, we recommend collecting the data in subgroups and utilizing an Xbar chart. Given that the subgroup sizes will likely be large, using X-bar and S control charts would be appropriate for this scenario. 

The recommended practice, moving forward, would be to do the following:
Create the control charts by determining a specific time period to collect the data
Determine if our process is in control
If the process appears to be in statistical control, cross-check our control limits with our initial specification limits and update our specification limits accordingly. Ideally, our specification limits will be as narrow as possible and centered around a relatively high forecasting accuracy.
If the process does not appear to be in statistical control, determine whether the points that violate our control limits have an assignable cause. It is important that we cross-check with our desired specification limits as well as distinguishing assignable cause variation from common cause variation. 
Standardize this process and continuously monitor and adjust our specification levels

Initially, when the company first implements this practice, several adjustments will likely have to be made to our “feasible” target specification levels. This is to be expected until we have standardized the process and clearly established the conditions under which to run the algorithm. Once we have done this, the company can continuously monitor the process, optimize its use of the forecasting algorithm, and, ultimately, predict hacks with a greater accuracy.  

Application of the DMAIC Process:

The hardest part of this project was probably finding the end to each individual step. Especially in our data laden case, there really was no definitive end to each step; we more had to stop, usually after going too deep into the analysis and tools of each step, to look at what we had and what we needed to call it good. In the very beginning of the Measure and Analyze phases, it was very easy to just start running whatever graphs were available on Minitab for our given data (continuous versus a few potential factors being attributes). These did help give insight into what variables we should test in further steps for being the most impactful to accuracy, but Minitab offers a lot of different graphs and not all of them were useful. 

While the data that was initially provided by the company did end up being a gold mine for information, it required a great amount of imputation and manipulation in order to get it to a point where we could actually analyze it and make real-world interpretations based off it. Real-world data is ugly; data cleansing was a crucial part of the process. Tying this concept back to the DMAIC process, the Measure, Analyze, and Improve Phases all require a very clear and specific focus as to what data/information is important. Additionally, while there is not always a clear definition of the end of each step, there are certain takeaways that are necessary. This meant we had to remove all the additional “noise” in the database provided by the company and extract the quantitative information that was most relevant to addressing what we had established in our problem statement. 

Another issue we struggled with was the level of information needed for the presentation and this report. The previous paragraph discusses how much data we ended up having unfiltered, but even after filtering and working with the data for our scope and purpose, there was still an overwhelming amount of information to investigate. The key was to focus on what was in front of us, not all of the possible variations and different metrics. No deliverables needed a full dissection of the algorithm and deep design of experiments, even if they were completed. The point of this project is to apply DMAIC in a way we can experience it, as real world as possible, and understand the process. With all of the inputs, we had to focus on the takeaways of each step and what action items we had. While the steps did not have clean breaks from one to another with us, there were still definitive points we could have said, “Okay, we have what we need. Let’s move on.” This is also aided by having a specific problem statement and scope to allow a strong focus on the problem itself and not all of the hypothetical “could-bes.” 







Appendix 

Appendix A: Process Flow Diagram



Appendix B: Plot of Average Number of Attacks per Month


Appendix C: 5Ys used to find underperformances in forecast.  
