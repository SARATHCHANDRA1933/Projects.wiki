Development and implementation of a discrete-event simulation model for dynamic evaluation of production scheduling strategies  

Abdulaziz al-Olayan, Brady Sweeney, Jason Ceresoli,                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     Sarathchandra Tumuluri, and Thomas Sansone


Department of Industrial and Systems Engineering 
Rochester Institute of Technology

ISEE-720: Final Class Project

Spring 2018 


Development and implementation of a discrete-event simulation model for dynamic evaluation of production scheduling strategies  

Abdulaziz al-Olayan, Brady Sweeney, Jason Ceresoli, Sarathchandra Tumuluri, and Thomas Sansone

Department of Industrial and Systems Engineering, Rochester Institute of Technology
Submitted: April 30, 2018 



ABSTRACT: Production planning and control has proven to be an integral part of the manufacturing and assembly processes conducted each day on small-scale and mass-production facilities around the globe. There are wide range of production scheduling methods that are employed in various productions environments. Understanding the effect of moving between one method or the other can be costly and inefficient if implemented in real-life. In this project, we present a discrete-event simulation model that was built to demonstrate how simulation can be used to evaluate different production scheduling strategies without disturbance to the actual production line.  We developed our model based on a case study of 6-station skateboard assembly facility. We have collected/generated approximate demand, process, material requirements and financial data for the facility, to be incorporated into our modeling system. Our team tested the model with 4-unique production scheduling methods. The model was able to compare all of those methods, and allow our team to distinguish the method which will yield the most desired outcomes, according to a set of defined metrics, including profits, order fulfillments rate, holding, and labor costs. Model assumptions and limitations, as well as areas of future work on the model are  discussed. 

Introduction and Background: 
Production planning and control (PPC) has been proven to be an integral part of the manufacturing and assembly processes which are conducted each day, both in small-scale and mass-production facilities around the globe. The effective use of PPC techniques usually leads to a more efficient, stable, and profitable manufacturing facility. The development and implementation of PPC, however, is usually a complex process, requiring significant mathematical and simulation modeling to be undertaken. Today, many of those modeling processes are written as a part of commercial softwares with dedicated engineers and technicians who are solely responsible of ensuring the integrity of those PPC techniques and the adequacy of adoption to each specific manufacturing or assembly line. PPCs usually take into account a set of parameters with the size of the set varying from case to case depending on the overall objectives of the manufacturing organization as a whole, or the manufacturing line as a part. 

One of the PPCs techniques is the master production scheduling system (MPS). MPSs are periodic production schedules that are given to a manufacturing or assembly line to schedule the operations of the line according to a desired number of output (e.g., units of a product). Those MPSs are usually based on a desiried objective taking into account a wide range of process inputs, such as staffing levels, lead times, line capacity, products due dates, costs, inventory management, etc. In essence, all MPSs are mathematical models that use a set of equations to find the best (or optimal) schedule that will achieve the desired objectives. MPSs provide an overall “picture” of what needs to be produced and when, which is considered vital information for any manufacturing or assembly facility. Given that they are wide-ranging set of techniques to develop MPSs models, evaluating the differences between those techniques can be time and resource consuming tasks. Such process would require a defined set of measurement metrics (revenue gained, resource utilization, etc.), assumptions among other modeling parameters. Automating the evaluation process can be of great benefit, providing real-time MPS process evaluation and understanding of the possible limitations inherent to the process. 

We introduce a simulation model that integrates the principles of MPS with a discrete-event simulation model to aid decision-makers in the facility to anticipate and evaluate the needs and performance of a facility based on a set of defined evaluation metrics. We further employ our model for a case study on a single line, 6-station skateboard assembly facility. We implement 4 production scheduling methods (i.e., MPSs) and we test how these methods compare to each other.  


Objectives:
As for any project, it is important for us to emphasizes our desired final objectives. Based on our chosen case of the Skateboard Assembly Facility (SAF), we have set the following to be our main aims: 
Develop a discrete-event simulation model that can mimic the SAF. The model will perform the production/assembly process needed to meet a known demand (per simulation time period) of a certain product. The aim of the model is to be able to evaluate a set of MPS techniques against each other.
Given demand values, develop four MPS plans that can be inputted into the simulation model for comparison purposes. The choice of those techniques should be based upon inspection of the demand profile over the simulation period. 
Methods and Modeling Data:
3.1. Modeling Data: 
Demand Data
For our model, we needed demand data for our proposed SAF. We have retrieve industry historical data based on small-scale (< $5 million in revenue) skateboard manufacturers in California for a 5-year reporting period. Our demand data is based on a randomized-augmented data that is based on the mean total revenue (in $US) of a total of retail sales of skateboards for a varying set of firms (average firm count = 112) for a period of 5-years. The data included, among other parameters, the total revenue, cost of sales, and cost of operations. We then transformed the data to a week-by-week demand in units, given an estimated retail price. The demand data used for our model is attached to the appendix of this report. Figure 1 below exhibits the overall trend and randomness of the demand over a period of 52 weeks. Note that Figure 1 shows only the total demand in units for each week. In reality, the demand is taken based on (i) amount of units, and (ii) due date and (iii) desired combinations of the product (the demand data was augmented to allow for a product mix to be simulated as well). 


Figure 1: Total weekly demand (in units of skateboards), all mixes 

Materials Data
For our company and simulation model, historical-data was used to identify the 13 unique components needed to produce the nine different product types of our final product (i.e, skateboards), which will make up our product mix. This product mix is described in Table 1 below, and it enabled us to develop the Bill of Materials (BOM).

Table 1: SAF Product Mix, describing each product being produced and providing all product codes that are used internally. 

Based on this BOM, we have conducted research for possible vendors of all of the materials and machinery required to produce the skateboards. From the vendors we also collected some additional information, such as the individual component costs, lead times, and minimum order quantities for each component and component supplier on the BOM.  The complete BOM, which includes part costs, part lead times, each supplier’s monthly ability, and each part supplier, as well as the total materials costs for each product in the product mix is shown below in Table 2. These total material costs do not account for assembly or labor costs, and they are not affected by the color of paint used because all of the paints have equal material costs.

Table 2: SAF Bill of Materials, showcasing costs, vendors, minimum order quantity and lead times. 

The above BOM clearly shows that our team decided to buy all of the components required to produce the skateboards. This decision was made because the choice will only affect how the process is completed within the factory and not how it is modeled, which we understood to be the aim of the project. Since the objective of this project is to simulate and develop a working model of a factory, which can be used to illustrate several aspects as well as the concepts of production control, in particular how the concepts are implemented and their effects, we assumed the make/buy decision to be outside of the scope of the project. Nonetheless, we have conducted significant research to make our estimations and our model as accurate and as realistic as possible for a factory which only assembles skateboards.

Process Data
We have used historical data obtained from the authors’ prior experience with a simulated skateboard assembly process, conducted in the Toyota Production Systems Laboratory (TPS) located in Rochester Institute of Technology in order to create a model facility for our simulation. The data includes the required number of stations to produce a skateboard, cycle times, takt times, per-station assembly times, and other process parameters that are physically modeled in the TPS.  Figure 2 illustrates an overall view of the facility layout (assembly line). The production line being modeled in our model facility contains six stations, which would each require a single worker and small inventories of the necessary materials. As Figure 2 shows, similar tasks are performed at Stations 1 and 2, Stations 3 and 4, and Stations 5 and 6, and this is due to the symmetrical nature of the product. This means that each pair of stations performs the same functions on opposite ends of each skateboard.
Figure 2: SAF assembly line layout, with each stations responsibility in the process. 

Figure 3, as seen below, displays the time study results for each station after line balancing was implemented, and it shows how each of unique assembly tasks are spread across the six stations. It also visually identifies Stations 3 and 4 as the bottlenecks of this production line with total times of 30.6 seconds each. These two stations are 3.6 seconds behind Stations 1 and 2 and 4.0 seconds behind Stations 5 and 6.

Figure 3: Time per station distribution (in seconds), based on time study conducted in the TPS. Each color represent a different task. See Appendix 1 for details. 

Financial and Facility Operational Data 
Through the combination of the data above and the requirements set forth by the desired deliverables of this project, we have estimated a set of financial and operational parameters needed to be inputted in our models, including all relevant financial (wages, costs of production, cost of machining, etc.) and operational (operating times, facility working schedules, inventory levels, etc.) data. We aimed that our estimations for these parameters be as close as to “real-life” as possible. In summary (further details are available in the appendices), in addition to the process parameters discussed above, we have assumed the following: 
Final retail price for any skateboard produced is SAF is $55.00.
Average Bill-of-Material cost per skateboard (for 3-different materials) is $34.98.
Regular labor cost are charged at $20 per hour, per worker
Overtime labor cost are charged at $30 per hour, per worker
Man hours required to produce 1 unit of skateboards is given by the total cycle time (see Appendix A). On average, this was estimated to be around 3.5 minutes, plus an additional margin of error. 
A period is equivalent to 1 working week. One standard working week is 40 hours of operations.
Maximum allowed allocation for overtime is 80 hours per week. 
Number of product families is set to 3, with a product “family” being defined by the type of material used to build the product.
Penalty cost for each item that is late, not delivered, or otherwise classified as an unmet demand is 50% of the retail price. 
Cost of holding raw (BOM) materials is 0.2% of the cost of that material (per period, per unit)
Cost of holding of products (skateboards) is 10% of retail price, per period 
Fixed costs, including all capital investments, break downs, and other stochastic operational parameters,  were not included in our model as they do not directly impact the desired outcomes of our simulation model. We note, however, that those factors can be integrated into the model by utilizing stochastic processes and financials features in the modeling software. 
Considering our objective discussed in section 2, we would like to note that the aim of this study was not to model the most accurate data (although our estimations are based on real historical data), but rather to develop a model that can receive a range of data inputs to produce an evaluation output. In other words, all of the data above is considered as “variables” in a set of equations, that can be subsequently evaluated through our model to produce the “response” variables. Within the imposed limitations of the model with respect to the process constraints, we intended for our model to be able to produce the output of the MPS and simulation results regardless of the actual values of those variables, i.e., for any assembly facility with the same modeling framework. 
Materials Requirements Planning 
In our modeling framework, we have implemented a Material Requirement Planning model for the procurement of raw materials. Economic order quantity (EOQ) employed were calculated once we had all of our process information for the facility because this data would later be necessary to enable the development of the MPSs and simulation model. These calculations were performed using the following set of equations:
Economic Order Quantity=2*Demand*Order CostHolding Cost
Reorder Point=12*Total DemandDays per Year*Lead Time* Quantity 
Our EOQ calculations were also based upon a set of assumptions that were necessary to evaluate appropriate EOQ values. Those assumptions were as follows:
Reorder Point is calculated at 50% of the lead time for each material, 
The Fixed Order Cost is $500 (inclusive of charges from our facility and the vendors) regardless of the quantity and the component is ordered,
10% of a can of Paint is used per product regardless of color used, 
Paint Shelf Life is 36 months according to the supplier,
Paint is purchased as 12 cans per order, 
Holding Cost of Paint is higher than other materials due to its limited shelf life, 
Holding Costs percentages were assumed to be 10% for every component other than the Paints.
Small components such as the washers, nuts, and bolts have high turnaround because their low costs enables a single order to last for a few years, 
The EOQ and Reorder Point formulas were then utilized to determine the quantity of each component to order and at what level of component inventory those quantities would be ordered. From these results we found that each of the Paints, Lug Nuts, Wing Nuts, and Washers were being ordered in quantities greater than their forecasted annual demand, and they would require 12.8, 3.5, 1.5, and 5 years to turnover, respectively. Every other component on the BOM was being reordered once or twice every year. Those results were considered adequate due to the nature of those parts. The EOQ calculations also provided an estimate of the average annual cost of all of the materials, which was $511,849.48.
3.2.  Master Production Scheduling (MPS) Methods 
As stated in the objectives section, in order for our model to evaluate the scheduling and the production process, 4-members of our team generated an MPS (given the demand data) based on a unique strategy. The choice of strategy was based on the team members best judgement of what an “ideal” production scheduled would be, given the team experience with production control. All MPSs developed were deterministic models.. The intent was to evaluate each of those 4 MPSs and determine which one will yield the highest levels of revenue for the SAF (among other metrics that are also measured). In the following subsections, we briefly describe each of those methods. 
Method 1: Constant Production Hours: 
In this method, the demand data was to divided into detailed month-by-month demand. The aim of this method was to level the production time at 40 hours per period (week) as warranted by the needed level of production for any given month. As the demand data varied significantly with peaks around the 6-month mark of the year, a “push back strategy” was also implemented to achieve the aim of this strategy. That is, for any period in which the total production time needed is more than 40 hours, the demand will be shifted into the next available (previous) period where there excess capacity of hours. In some instances and for certain product mixes, the shift of production can be carried back in the schedule for more than 10 periods. In other words, according to our cycle time, our maximum possible throughput per 1-week period would be 480 units (which equals 40 hours of production). Below is a pseudocode summary of the employed logic:
For all periods where T > 40;
Look for any previous periods where T < 40;
While that period T < 40, 
shift units production until that period T = 40; 
Repeat until all periods T = 40 or all demand is met; 
Where T is the total time of production needed to meet the demand for that period.  This strategy was able to “level” the production time heuristicly, such that the number of hours per period is constant at 40 hours per week, or until the demand is met. Figure 4 below exhibits the number of hours of production per period (for all 52 periods) The “monthly” periodic planning was used in the development of this method, however, to ensure consistency with the other methods discussed subsequently, reporting is shown for the default period (week). It should be noted this method does not guarantee capacity-production for all periods, as for some instances such production is not warranted by the demand (for example, as seen in Figure 4, for the initial 3 periods, there is no significant demand that will require 40-hours of production, and thus no excess production is scheduled. Similarly, since this method shifts the production “up” the schedule, periods past week 46 have no production at all, because periods before period 46 had sufficient capacity to meet the demand for all the remaining weeks of the year. The major limitation of this method is the high cost of holding the inventory, as excess production is needed to meet “future” demand. This method uses the per-period demand, assigned by the due date of each demand order (i.e., an order that has a due date in week 3 is placed in the first iteration of this method in week 3, but might be shifted depending on the logic previously described).  


Figure 4: Method 1 summary. Hours of Production Leveling at 40 hours.

Method 2: 6-month Stocking (Level) Program:  
Given the known demand profile for SAF, we have experimented implementing a stocking program which reduces the operational time needed to meet all yearly demand. Specifically, we have examined the possibility of operating on 6-month schedule, duration which the maximum capacity of SAF is consumed by doubling the allocation of time for each week of production to 80 hours per week. The rationale behind the strategy is our observation that the demand is outpacing the facility operational capacity in a few periods over the course of 52 weeks, whilst for the most of the periods, the facility is operating well under the capacity. In essence, the production schedule was produced by finding the amount of capacity available in each week for the first 25 weeks. Then the excess capacity is used to produce all skateboards, with the ratio of skateboard type taken from our product mix. This strategy allowed us to build up inventory for the limited-frequency (but high) spikes in demand. 
Method 3: Year Level Strategy: 
Our third method which we evaluated was a level-production strategy. This method is a well-known industry strategy which aims at achieving a balance between capacity, demand, and cost minimization. As given by its name, in this strategy the production rate is kept constant, thereby the resources utilization also remains constant. However, as for any MPS strategy, this process has some disadvantages, including, for example, the inability to respond to significant demand variations over time and the rapid increase of inventory levels if the demand does not decrement the inventory level to a level on which the holding cost is justified. 
For our SAF case study, we have implemented the strategy as follows:
Given the labor hours required to produce 1 unit, then the time required to produce xnumber of units is given by:
T=0.08x
Since the number of working hours per week will remain constant in a level strategy, denoted as y, then the number of product i, where i is a product defined in the product mix, is given by:
xi =y0.08
From the equation, it is known that the number of products produced is to be constant because y is constant. Given the objective of this strategy was to minimize the overall variable costs, we assumed a value of y=10 hours per week. As such, x=125units. This will ensure the demand is met for each of the product mixes.  
The production rate was kept constant until the demand for the product in the 1-year evaluation period is met.  Denoting the total 1-year demand for product i as Zi , then the the number of products to be produced must, in this strategy, satisfy the condition given by:
t=1NXit = Zi      i
Where Nis the total number of periods (week, equal to 52). 
Method 4: Demand Chase: 
In this method, we simplay allowed the model (the simulated SAF) to produce products as needed; hence, “demand chase.” That is, the facility makes the products required for each order received once that order is received. This strategy is a well-known strategy for facilities assembling or producing products which require low cycle times (as in our SAF case), as well as other situations where such strategies are warranted by the nature of the business or the products (seasonal, date-obsolete, etc.).  In addition, as this strategy is usually considered a “default” for production control purposes to which otherwise er strategies  are compared to, we have considered this method in our model. 
3.3. Discrete-Event Simulation Formulation: 
Our simulation model was developed using Simio®  (Simio, LLC, Pittsburgh, PA). Our simulation method consists of a representation of the actual SAF and an overview of the model is shown below. 
Figure 4: SAF simulation layout, showing interactions between modules 

The model structure consists of three main modules; forecasting (which in practicality is the demand values), inventory, and the production scheduling as shown in Figure 4. The forecasting module is the demand-date input module. This process consists of an extraction from Excel as an external database. The inventory module is responsible for monitoring all the material (raw goods) levels and placing replenishment orders from our suppliers. This module tracks each station and monitors the current consumption rate which is used in conjunction with the current inventory levels and lead time to provide the logic for when a supplier replenishment order should be placed (according to the EOQ model, discussed in section 3.1.). Lastly, the production scheduling module will control the actual release of orders to the production line. The simulation inputs and outputs are defined and displayed in Figure 5 below.
 Figure 5: Simulation input-output definitions 

3.4. Simulation Processes and Logic: 
In addition to the overall conceptual description detailed in the section 3.3 above, our model performs a set of processes which are executed upon a Simio ® -integrated logics. We describe the main aspects of those processes and logics below. 
The simulation was developed to act as an execution system for different MPS and demand orders. The MPS and demand orders are fed into the model using data tables. By importing new data, the model can be rerun and MPS performance evaluated. 
The logic for the simulation begins with a series of events  that are triggered at the beginning of each period . First, the fulfillment process begins by creating the number of entities for all the demand orders that were submitted in the given period. Those orders will then attempt to consume the products from the finished goods. If there is sufficient stock available the order entity will consume the products and depart the system while reporting statistics on time to fulfill. If there is not sufficient stock, the order will wait in the system for products to be produced. 
Meanwhile, at the beginning of each period production orders are created and fed into the production line. These orders are created via the MPS table which specifies the quantity and specific products to produce. This triggers individual production orders to be created and split into the quantity that is required. These split production entities are run through the 6 stations of the production line. Each station consists of a processing time and consumption of raw materials. Once a production order is finished, a skateboard product is produced and placed in inventory. 
The model is also using a replenishment system to represent the supplier orders. This logic is based upon the  EOQ method with a set reorder point. Once the stock of a given raw material falls below the reorder point, a replenishment order is triggered. The lead time is also represented in the model as a travel time for the replenishment order to arrive to the factory. This reorder point data and EOQ are stored centrally in a data table to allow easy manipulation.  Shown below (Figure 6) is the facility view of the simulation line. The three main sections of replenishment, production and order fulfillment modules are shown. 

 Figure 6: Simulation Facility (SAF) overview 
Results: 
4.1. Methods Simulation Results:
The model was used to determine the impact of the MPS methods previously described on the overall performance of the facility. In particular, we have compared the methods against each other using the following metrics:
The number of orders fulfilled by the time they are requested to be fulfilled (i.e., by the due date of the order)
Revenue generated, 
Overall holding costs, and
Overall labor cost 
The evaluation of the methods in the simulation model indicated that Method 1 and Method 3 are both unable to meet all of the demand orders on time (around 24% of the orders became overdue), whilst Methods 2 and 4 were able to meet all of the demand on time, as shown in Figure 7. 

 Figure 7: Timely order fulfillment by methods evaluated 

The evaluation of the methods in the simulation model indicated that Method 1 and Method 3 are both unable to meet all of the demand orders on time (around 24% of the orders became overdue), whilst Methods 2 and 4 were able to meet all of the demand on time, as shown in Figure 6. 
For all of the other metrics (financials) our results indicate that the “chase demand” strategy is substantially better than all others. Chasing the demand (Method 4) yields a profit of around $970k over the course of 1 year, compared to a profit of less than $400k for the next nearest method (Method 2). As previously stated, this was expected since the demand profiles inputted were of high variation, with major spikes that are more 4 times the average demand per period. Chasing the demand will eliminate the need to carry any significant inventory, while at the same lower the production rates for most of the year when the demand is very low relative to the maximum capacity of the facility. Figure 8 below exhibits a summary of our results, comparing all 4-methods. 


 Figure 8: Financial comparisons of all 4 methods using selected metrics 

Overall, based on the results obtained from Figures 7 and 8, it can be stated that the ideal scheduling system for SAF is the chase demand strategy (Method 4). Using this method, profit is maximized and no orders are delivered late. However, as for any modeling process, it is important to understand the limitations behind these results, as any future work that addresses those limitations may yield different results for the SAF case study.  We discuss the limitations in the following section. 
4.2. Simulation Intended Limitations:
Considering the nature of this work as a class project, we have applied some idealization limitations  to the simulation logic. Considering our objectives, we have determined that our model major limitations are:
Workers in the factory are required to work for the required number of hours to meet all requirements set forth by the MPS. This is not reflective of actual real-world systems, because workers tend to prefer to work at a consistent pace instead of varying hours. For instance, in our model the workers might need to work only 10 hours in one week and then over 50 hours in another week, depending on the requirements,
Our modeling process does not include any stochastic parameters, such as random breakdown of machines or scheduled downtimes, 
No partial fulfillments are allowed. If one order requires a set of products, that order is fulfilled only when all products are available to be shipped; 
While those limitations and the assumptions previously discussed in section 3 may impact the reproducibility of the results under “realistic” conditions, we note that our model is able to address most of those limitations in the future. Due to the time constraints of this project, we are stating those limitations and assumption for the current iteration of the model. However, we also emphasize that, considering our objectives, the model has been found to be very robust in terms of MPS method evaluations, Most of the inputs of the model can be changed dynamically to allow for the inclusion of many additional factors that can impact the metrics of evaluation, such as comparing different inventory management policies, and/or incorporating randomness into the operational characteristic of SAF. 

Conclusions: 
This project was submitted as a final class project for ISEE-720.01 at Rochester Institute of Technology for the Spring 2018 semester.  In this project, our team developed a discrete-event simulation model for a case study facility that assembles skateboards. We built the model upon demand data found for small skateboard manufacturers in California. Our model’s objective was defined as: evaluate the different production scheduling methods against a set of defined metrics, including order fulfilment and various financial outcomes resulting from the implementation of each unique method. Notwithstanding the limitations and assumptions made in the process of the development of the model, the model was able to effectively compare the different production scheduling methods examined by our team and distinguish the best of those methods.  Future work on this model could further enhance its validity by minimizing the current limitations and capturing more “real-world” scenarios in which process randomness is also considered.  

Acknowledgements: 
Our team would like to acknowledge the help of Ahmed Aljohani and Mickey Evans who were part of our team for the initial phases of this project.  Their work on data collection and project presentations were used for various iterations of this project.  

References :
McDill, M. E. (n.d.). The Fundamental Assumptions of Linear Programming. Retrieved April 02, 2018, from www.courses.psu.edu/for/for466w_mem14/Ch11/HTML/Sec5/ch11sec5

P.M. Ferreira, Course notes: Production Planning and Control, University of Illinois at Urbana-Champaign, 2004.

BizMiner. (2017, December). Industry financial report (5 year); [451110.1201] Sector: Skateboard & Equipment Stores; sales class: <$5M. Retrieved from the BizMiner database.



Appendices 
Skateboard processing time data per task



