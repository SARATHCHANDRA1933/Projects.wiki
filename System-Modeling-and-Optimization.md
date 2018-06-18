ISEE 601: Systems Modeling and Optimization
Final Project Report
December 12, 2016
Resident Scheduling Problem at Rochester General Hospital
Group 3: Bikram Singh, Kavish Kathawala, Sarathchandra Tumuluri
1.Introduction 1.1 Introduction and Problem Statement
Medical residency is a period of training that is required for medical professionals who have had a medical degree and who wants to practice medicine in Hospital. Normally the duration of medical resident program is of 3 years except for some specialized field. Every year Rochester General Hospital (RGH) receives 20 new medical residents each year resulting in an average of 60 residents in total. The problem that needs to be addressed is “How to schedule 57 residents to 17 Units (Electives, Ambulatory & Inpatient) in a year?” The somewhat challenging part lies in solving this problem along with fulfilling the restrictions and limitations imposed by RGH in terms of units, residents, weeks, groups, vacation preferences, night shifts, electives.
1.2 Methodology
In order to address this problem, the team decided to follow CDIO-Conceive, Design, Iterate, and Operate-approach. The first step was to have a thorough understanding of the problem and brainstorming on the ideas on how to proceed (Conceive). Next step was to trim the problem into a small data set with reduced number of residents, weeks and units followed by preparing a mathematical model, solving it on AMPL and comparing the results with the given data set (Design). Then the team decided to implement the same model on the actual data set, solving it on AMPL using Multi-Objective Programming. Then the output was analysed and the process was iterated where in some changes were made in the mathematical model in order to fine tune the problem (Iterate and Operate).
2. Assumptions
There were some assumptions that were made before and during the course of this project, which are listed below:
Assumptions:
Following were the assumptions made while addressing the problem:
 No extra incentive is being provided for doing night shifts
 A resident in year 3 has more practical experience than year 1 and 2 year residents in terms of exposure to different units and treating a variety of patients
 All units except for night shift followed the same timings on weekdays and weekends
3. Constraints and their Significance
A fair schedule was based on the fact that certain conditions were deemed necessary to be fulfilled at any cost (hard constraints) and one’s which were nice to have (soft constraints).
3.1 Hard Constraints
At the beginning of the year each resident is assigned to an outpatient clinic where they must work during a three year program.
𝑀𝑢𝑚𝑖𝑛.𝑆𝑟𝑢𝑡≤Σ𝑋𝑟𝑢(52,𝑡+5𝑛)𝑚𝑖𝑛𝑛=10𝑛=0 ∀𝑢∈𝑂,𝑟∈ 𝑊𝑢,𝑡∈{1..5}
The hospital must ensure that at least one member of each group is rotating at the respective clinic every week so as to maintain continuity of care.
Σ𝑋𝑟𝑢𝑡𝑟∈𝑅𝐺𝑔≥1 ∀ 𝑔∈𝐺,𝑢∈𝑂𝐺𝑔,𝑡∈𝑇
A resident must not be allowed to rotate in an outpatient clinic to which he was not assigned.
Σ𝑋𝑟𝑢𝑡𝑡∈𝑇=0 ∀ 𝑢∈𝑂,𝑟∈𝑅−𝑅𝐺u
A resident working in an outpatient clinic must start his rotation only once in the first five weeks. ΣΣ𝑆𝑟𝑢𝑡𝑡=5𝑡=1=1𝑢∈𝑂 ∀ 𝑟∈𝑅
A resident is required to complete a minimum number of rotation in a given unit throughout the year. It is necessary to make sure that only residents that are allowed to work in a particular unit are considered.
𝑀𝑢𝑚𝑖𝑛≤Σ𝑋𝑟𝑢𝑡𝑡∈𝑇 ≤𝑀𝑢𝑚𝑎𝑥 ∀𝑢∈𝑈,𝑟∈𝑊𝑢
Though it sounds obvious, we still felt the need to make sure that a resident can rotate in only unit in a given week.
Σ𝑋𝑟𝑢𝑡𝑢∈𝑈=1 ∀ 𝑟∈𝑅,𝑡∈𝑇
As given in the problem statement, one of the critical constraints was that the resident should not be allowed to undergo more than 3 consecutive night shift in the given year.
ΣΣ𝑋𝑟𝑢𝑗𝑗=𝑡+3𝑗=𝑡𝑢∈𝑁𝑈 ≤𝑁𝑚𝑎𝑥 ∀ 𝑟∈𝑅,𝑡∈{1..49}
A resident rotation in a given unit should last a number of consecutive weeks between a minimum and a maximum number of weeks
Σ𝑋𝑟𝑢𝑗≥𝐷𝑢𝑚𝑖𝑛𝑗=𝑡+𝐷𝑢𝑚𝑖𝑛−1𝑗=𝑡.𝑆𝑟𝑢𝑡 ∀𝑢∈𝑈,𝑟∈ 𝑊𝑢,𝑡∈𝑇
Σ𝑋𝑟𝑢𝑗≤𝑗=𝑡+𝐷𝑢𝑚𝑖𝑛−1𝑗=𝑡𝐷𝑢𝑚𝑎𝑥 ∀𝑢∈𝑈,𝑟∈ 𝑊𝑢,𝑡∈𝑇
There were certain units that required that require resident rotation every week. Σ𝑋𝑟𝑢𝑡𝑟∈𝑊𝑢≥1 ∀𝑢∈𝐸𝑈,𝑡∈𝑇
Additionally, a resident should not work in a unit in which he is not allowed to work.
Σ𝑋𝑟𝑢𝑡𝑟∈𝑉𝑦=0 ∀𝑢∈𝑈,𝑦∈𝑌−𝐾𝑢,𝑡 ∈𝑇 One of the most important constraint was to link the variables defining the starting point and the actual rotation for a given resident in a particular unit. This constraint made sure that a resident in rotation in a given week can be a) either they are starting the rotation in that very week, b) the resident must have worked in the previous weeks, and is working since they are required to complete a minimum number of consecutive shifts in that unit. 𝑋𝑟𝑢𝑡=Σ𝑆𝑟𝑢𝑗𝑗=𝑡𝑗=𝑡−𝐷𝑢𝑚𝑖𝑛+1 ∀𝑢∈𝑈,𝑦∈𝐾𝑢,𝑟∈𝑉𝑦,𝑡∈{𝐷𝑢𝑚𝑖𝑛..52}
As a part of the multi-objective approach it was mandatory to have all the objective functions in the same units. Hence we decided to convert the objective function: vacation preference to number of rotations.
𝑋𝑟′𝑉𝐴𝐶′𝑡=𝑉𝑟𝑡1 ∀ 𝑟∈𝑅,𝑡 ∈𝑇 𝑆𝑟′𝑉𝐴𝐶′𝑡=𝑉𝑟𝑡2 ∀ 𝑟∈𝑅,𝑡 ∈𝑇
Also, as an input to the third and fourth objective function an additional new set of constraints were given which are mentioned below. These constraints made sure that we do allow very little flexibility to the value of the objective function previously obtained to reduce infeasibility and pre-solve errors. ΣΣΣ𝑋𝑟𝑢𝑡𝑡∈𝑇𝑟∈𝑅𝑢∈𝑁𝑈≤𝑂𝑏𝑗2𝐵𝑒𝑠𝑡±10 ΣΣΣ𝑋𝑟𝑢𝑡𝑡∈𝑇𝑟∈𝑅𝑢∈𝐵𝑈≥𝑂𝑏𝑗3𝐵𝑒𝑠𝑡±10
3.2 Soft Constraints
In addition to the other requirements, there were some nice to have constraints.
A minimum and maximum number of residents of year 1, 2 and 3 are mandatory to schedule a rotation in a given unit.
𝑅𝑢𝑚𝑖𝑛+𝑞𝑢𝑦𝑡1≤Σ𝑋𝑟𝑢𝑡𝑟∈𝑉𝑦 ≤𝑅𝑢𝑦𝑡𝑚𝑎𝑥−𝑞𝑢𝑦𝑡2 ∀𝑢∈𝑈,𝑦∈ 𝑌,𝑡∈𝑇
A resident was required to perform 1/3rd of the rotations in Ambulatory, Inpatient and Elective Units.
ΣΣ𝑋𝑟𝑢𝑡𝑢∈𝐴𝑈𝑡∈𝑇 +𝑘𝑟1≥13ΣΣ𝑋𝑟𝑢𝑡𝑡∈𝑇𝑢∈𝑈 ∀ 𝑟∈𝑅
ΣΣ𝑋𝑟𝑢𝑡𝑢∈𝐵𝑈𝑡∈𝑇 +𝑘𝑟2≥13ΣΣ𝑋𝑟𝑢𝑡𝑡∈𝑇𝑢∈𝑈 ∀ 𝑟∈𝑅
ΣΣ𝑋𝑟𝑢𝑡𝑢∈𝐼𝑈𝑡∈𝑇 +𝑘𝑟3≥13ΣΣ𝑋𝑟𝑢𝑡𝑡∈𝑇𝑢∈𝑈 ∀ 𝑟∈𝑅 A resident was also required to satisfy the condition of meeting the maximum and minimum requirements of rotation for a unit during a 3year period. In addition to the rotation to be carried out this year, we also considered the number of weeks of rotation already performed by year 2 and year 3
Residents during previous two years.
𝑊𝑢𝑚𝑖𝑛−𝑝𝑟𝑢𝑦1≤Σ𝑋𝑟𝑢𝑡+𝐽𝑟𝑢𝑡∈𝑇 ≤𝑊𝑢𝑚𝑎𝑥+𝑝𝑟𝑢𝑦2 ∀𝑢∈𝑈,𝑦∈ 𝐾𝑢,𝑟∈𝑉𝑦
4. Objective Functions
There were four objective functions all of which had to be satisfied. We adopted a multi-Objective approach to solve the problem. Out of the 24 possible priority combinations, we chose the below order based on our assumption of resident satisfaction and health and exposure in all units being of utmost importance.
Maximize Vacation Preference: ΣΣ𝑋𝑟′𝑉𝐴𝐶′𝑡𝑡∈𝑇𝑟∈𝑅
Minimizing Night Shift Rotation: ΣΣΣ𝑋𝑟𝑢𝑡𝑡∈𝑇𝑟∈𝑅𝑢∈𝑁𝑈
Maximizing Elective Rotations: ΣΣΣ𝑋𝑟𝑢𝑡𝑡∈𝑇𝑟∈𝑅𝑢∈𝐵𝑈
Minimizing Penalties: ΣΣΣΣ𝑞𝑢𝑦𝑡𝑖𝑖=2𝑖=1𝑡∈𝑇𝑦∈𝑌𝑢∈𝑈 + ΣΣ𝑘𝑟𝑖𝑟∈𝑅 𝑖=2𝑖=1+ ΣΣΣΣ𝑝𝑟𝑢𝑦𝑖𝑖=2𝑖=1𝑦∈𝑌𝑢∈𝑈𝑟∈𝑅
5. Output Analysis:
Number of rotations across all units:
The graph visually depicts that Elective units are given top priority compared to other units and hence is maximized as required by the RGH, compared to other units.
Night Shift Rotations
The graph indicates that year 1 and 2 residents have more night shifts compared to third year residents. There are two main reasons for this. First one is that year 3 residents are allowed only to rotate in 2 of the 3 night shift units; and another reason being the night shift units itself are very restrictive in terms of weeks for which a resident can rotate.
0
200
400
600
800
Number of roations accross all units
…
Maximizing Elective Rotations
This problem could be taken care by implementing an additional constraint that restricts the total night shifts of year 1 & 2 residents to a maximum of 6 in a year.
Vacation Preference:
Initial results showed that too many residents were going on vacation in specific weeks (27 and 28). Although the restrictions and limitations were all fulfilled but it is not desirable for any hospital wherein these many residents take vacation at the same time. To solve this problem an additional constraint was imposed which ensures that no more than 6 residents are in vacation during any week and the next graph represents how the vacations are now properly balanced. The value of the objective function did reduce from 1393 to 1289, but the schedule obtained now was a much fair on the part of the hospital authorities.
6. Recommendations for RGH (Future Improvements)
The team would like to suggest following recommendations to RGH so as to have a better quality of schedule:
 Introducing a buffer unit between night shifts and normal shifts so as the residents do not have to visit the normal shift on the same day wherein he/she had returned from night shift.
 Ensuring that no more than 6-8 residents go on vacation in the same week. This is to ensure that sufficient number of residents are there in the given unit to take care of the patients.
 Revising the limits for number of rotations for a 3 year period to have a more balanced and unbiased schedule, since the 1st year and 2nd year residents may not be able to fullfill the conditions.
 Revising the limits on night shift rotations for year 1 and 2 residents so that night shifts get equally distributed among residents of all years.
0
10
20
30
1
5
9
13
17
21
25
29
33
37
41
45
49
Number of Residents
Weeks
Vacations
0
5
10
1
4
7
10
13
16
19
22
25
28
31
34
37
40
43
46
49
52
Number of Residents
Weeks
Vacations
0
5
10
0
10
20
30
40
50
60
Number of Night Shifts
Resident ID
Minizmizing Gap between Night Shift Rotations
Appendices
A. Sets
R All residents
Y Years
Vy Residents in year y, y∈Y, Vy ⊆R
U All units
Wu Residents allowed to rotate in unit u∈U, Wu⊆R
O Outpatient Clinics
G Clinical groups
Ku Residents of year y allowed to rotate in unit u∈U, y∈Y, Ku⊆Y
AU Ambulatory units
BU Elective units
IU Inpatient Units
NU Night Shift Units
EU Units that require resident rotation each week
RGg Residents assigned to group g(Yellow, Blue, purple, Blue, Orange) RGg⊆R
ROo Residents assigned to outpatient clinic O(TWIG or OPD) ROo⊆R OGg Outpatient clinic assigned to group G B. Parameters
Arg binary; 1 if Resident r∈R is assigned to clinic group g∈G, else 0
Bgo binary; 1 if Clinic group g∈G is assigned to outpatient clinic o∈O, else 0
E Number of weeks after which a resident r∈R must return to the outpatient Clinic
Mumin Minimum number of weeks of rotation a resident must complete in a year in unit u∈U
Mumax Maximum number of weeks of rotation a resident must complete in 1year in unit u∈U
Dumin Minimum duration of each rotation in a unit u∈U
Dumax Minimum duration of each rotation in a unit u∈U
Ruymin Minimum number of residents of year y∈Y required to schedule a rotation in unit
Ruymax Maximum number of residents of year y∈Y required to schedule a rotation in unit
Nmax Maximum number of consecutive rotations in night shift units
VCrt Vacation preference of resident r∈R in time period t∈T
Jru Number of weeks of rotation performed by resident r∈R in unit u∈U in last 2 years
Wumin Minimum number of weeks of rotation a resident must complete over a 3 year period
Wumax Maximum number of weeks of rotation a resident must complete over a 3 year period
Valrt Stores unique value of unit u for a combination of resident r∈R and time t∈T
Obj2best best value of the objective function Night shift Rotations
Obj3best best value of the objective function Elective Rotations
Obj4best best value of the objective function Penalties
V1rt Parameter for fixing the week in which the resident is on a vacation V2 rt Parameter for fixing the week in which the resident starts his vacation period
C. Variables
Xrut binary; 1 if a resident r∈R is assigned to unit u∈U in time t∈T, otherwise 0 Srut binary; 1 if a resident r∈R start the rotation in unit u∈U in time t∈T, otherwise 0
qiuyt piruy Penalties enforced to increase feasibility among all the constraints
kir
D. References
Fourer, R., et al. (2003). AMPL: A Modeling Language for Mathematical Programming, Thomson/Brooks/Cole.
Rardin, R. L. (1998). Optimization in Operations Research, Prentice Hall.
Winston, W. L. (1987). Operations research: applications and algorithms, Duxbury Press.
Fourer, R AMPL Modeling Language. https://groups.google.com/forum/?hl=en#!forum/ampl