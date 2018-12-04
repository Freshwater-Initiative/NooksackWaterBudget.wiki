[To do Project description]

## Q&A on model coupling:

**Q: Does return flow from non-irrigation get calculated outside of the return flow internal loop?**

A: 

**Q: How do user withdrawals get aggregated? for parameters such as recharge (R1), upwelling (R3), return flow, and commercial/municipal/industrial water users?**

A: 
1. Each user has a volume of withdrawal per day, or flow rate = Q1
2. Q1 is summed per year to get a total flow in each year of the model time series = Q2
3. Q2 is divided by 365 to get the average daily flow rate = Q3  

**Q: How does the surface model get recharge depth from irrigated area and depth from non-irrigated area?** 

A: 

**Q: How do you aggregate the recharge for all users per drainage? What corresponding areas are used for recharge from different water uses?**

A: 

**Q: How is volume calculated? Which lines of code and which files?** 

A:

**Q: How is depth calculated? Which fractional areas are used?** 

A:

**Q: Where are the shapefiles used for each type of water users? How do I access and update that data?** 

A: 

**Q: How do you know the code is correct?** 

A: [compare Fortran and C code; compare daily average ouputs to the the annual sum or recharge]