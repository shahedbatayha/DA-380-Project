# 1: Idea Of Project

This project builds a discrete-event simulation of a campus coffee shop using Python and SimPy.
Every customer goes through three stages: Cashier (order and pay) → Barista (drink preparation) → Pickup.
The model covers a 4-hour working day with changing arrival rates, three customer types, customers who
leave because of long queues, staff breaks, and card-machine failures.

**Driving question:** What is the lowest-cost hour-by-hour staffing plan that keeps at least 80% of
customers waiting less than 5 minutes in total, and how sure are we?

**Problem:** With the assumed current staffing (2 cashiers, 3 baristas, 1 pickup), about 80% of customers
wait less than 5 minutes over the whole day, but only about 73% in hour 2 and 75% in hour 3. The barista
stage is the bottleneck during the rush periods.

**Result:** The cheapest plan found that meets the target costs 59 JOD per day, compared with 64 JOD today,
but about 8% of customers leave. We recommend a safer plan at 64.5 JOD per day: 93% of customers wait
less than 5 minutes and only about 2% leave.

**Note:** Wages, staffing levels, breaks and failure rates are assumptions, so the costs depend on them.

#########################################
# 2: Team Members and what each person worked 
@@@#######################################

Saba (Stage 01): Data Preprocessing

Checked the raw dataset (300 customers, 11 columns) and confirmed it had no missing values or duplicates.
Added missing values to 20% of the rows and 3 duplicate rows as a cleaning exercise.
Filled the missing values with the median and mode, and removed the duplicates.
Checked for negative values and outliers, and plotted customer types and time periods.

Norsan (Stage 02): Input Modeling

Estimated arrival rates per 15 minutes and showed with a chi-square test that they change over time.
Checked the independence of interarrival times with a lag plot, ACF and Ljung-Box test.
Fitted four candidate distributions to the service times and compared them using AIC, KS and bootstrap tests.
Showed with Kruskal-Wallis and Dunn tests that service times differ by customer type.

Sura (Stage 03): Simulation Model

Built the three-stage SimPy model: cashier, barista and pickup.
Included time-varying arrivals, balking, reneging, hourly staffing, breaks and card-machine failures.
Verified the model with a hand calculation, queueing theory and 10 extreme-condition tests.
Ran the 30-day baseline: 78.6% of customers waited less than 5 minutes, and the barista stage was the bottleneck.

Aya (Stage 04): Verification and Validation

Verified the model with an event trace, M/M/c and M/G/c comparisons, and 7 extreme-condition tests.
Compared simulated arrivals, customer mix, balking and reneging with the observed data.
Justified a terminating study and used 226 replications to reach ±5% precision.
Applied common random numbers (48% variance reduction) and antithetic variates (6%).

Shahd (Stage 05): Experiments and Optimisation

Ran a 2³ factorial experiment on cashiers, baristas and the express lane, with main and interaction effects.
Searched for the cheapest hourly plan meeting the 80% target: 59 JOD per day, compared with 64 today.
Compared the best five plans using paired confidence intervals with Bonferroni correction.
Built a metamodel (R² = 0.92 for waiting time) and tested 20% and 40% higher demand.
