This is CostlyEnchanting WIKI

> **enchant:**  
>>   # How many percent of levels should plugin take from player  
>>   **cost: 100**  
>>   * if player who has level 41 enchant item with 30lvl then this player will have level 11 for cost=100 and ROUND  
>>   * if player who has level 41 enchant item with 30lvl then this player will have level 26 for cost=50 and ROUND  
>>   * numbers over 100 works too  

> \# Round level by [FLOOR,ROUND,CEIL]  
> **round: CEIL**  
> * read first about rounding functions here  
> * for cost=51 and CEIL where player enchant 30 lvl -> final cost will be 16 levels because ceil(15.3) = 16  
> * for cost=51 and FLOOR where player enchant 30 lvl -> final cost will be 15 levels because floor(15.3) = 15  
> * for cost=1 and CEIL where player enchant 5 lvl -> final cost will be 1 level because ceil(0.05) = 1  
