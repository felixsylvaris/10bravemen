# About
Vibe Code game which is small econ simulator of tiny country. 
It should contain GDP, wages, trade, products, taxes, death. 

## Goal
Dont worry. Be happy. Make our pops prosperous. 
No unemployment. 
Grain for Everyone. 
Wine for Everyone. 


## Board
We have boxes, sliders, and pops. 

### Boxes
We could put pops into boxes. Just point and drag, or reclick. No charge for now. 
Unemployed box - We can drop ppl here for no work. They still eat. 
Family box - We place a pop here, and it generates 1/15 child each turn. Once we collect whole child we get +1 unemployed in box. New pop. And counter zeros. We can place more pops into Family. 

### Land boxes. 
Generate 3x3 grid of land. Each box could have name. Each could have fertility class. Which defines how well it grows crops. And frequency is how often it appears. 
1. -20% freq 0.2
2. -10% freq 0.3
3. 0 freq 0.4
4. +10% freq 0.1
5. +20%  freq 0.1

We can employ only 1 man into agriculture per box. So no 2 workers for double crops. 
Grain Production normally is it 10 grain per square. 
Wine Production normally it is 5 wine per square. 

Production=(Base+5*Tools?)*Fertility*(1+0.5*Tech)*(1+0.1*Edulevel)
Tools: Each farm needs just 1 tools. If pop has price of tools in pockets it buys it, and tool value is 1 this turn. This is refreshing tools, we use them extensivly, so they use off. 


At game start all boxes produce grain. Has 1 man. (and 1 man is unemployed)  

### Pops
Pops are objects. And could have name. They are immortal (almost). 
They have property: "Favorite Sector (Wine, grain, Tools)" and Edu level (0,1,2)
Education level has real and discreat value. So pop can have 0.8 edu, but it counts as 0. And 1.2 counts as 1. 

#### Education 
There is education box. Each pop in education box cost 1 coin. Each turn in box gives 0.2 of education. Education could be fancy list. like {Grain:[0,0.2]}. We need to select what we teach in drop down menu. 

### Tech 
We pick drop down list what we want to progress. There is Grain, Wine, Tools. Each ear we can make 1/5 progress to next level. There are 10 levels for each. We can pick None. It cost 1+levelpresent coins to research. 

### Wages
We are hyper capitalist for now. At start of turn Each farm sells own good for national price and adds it to the own pocket. pop Object should have pocket property. Which is money account. We asume we are society  of small enterprices. 

### Local prices
For each good we calculate estimate demand = pop.no. * {Grain:10, Wine:5,Tools:1} 
National stockpile: Unsold but present goods hit national stockpile. We are very good at preservation. 
Local price = Base*Max(0.5, Min(2,Estimatedemand/Stockile))

### International market
There is only one. And we teleport goods. 
Products:
Grain 10c
Wine 30c
Tools 30c. 
National prices: For now they are equal to worldwide. 

Trade:
Trade happens before pops can access market, but after the production. There is trade tab, where we select quantity direction if it is export or import for each good. 

### Turn procesing
Pops try to buy tools from national stash. 1 tool per farm. 
We produce stuff. 
We attempt to to import export. 
We consume. 

Consaumption, each pop will look at own pocket and try to buy 10 grain first. Then if they have more 500 coins in pocket will buy 5 wine. If pop cant feed itself with grain we get -1 on hunger meter. 

**Hunger meter**
It has 100 value, each time pop cant buy grain out of pocket it has -1 for each pop. When it reaches 0, one pop dies at random, and we reset to 100. 

**Social Spending**
We can tickbox pop to give it 100 coins each turn

## Taxes
Each time pop buys wine or grain we get 20% of that money for tresure. Tools use fancy VAT magic and avoid tax. 

#### GDP
GDP is equal World price[]*OurProduction[]
It is visible, but does nothing, which is totally different from real world. 



# Are you winnin Pop?
There is victory meter 0/100. 
Each time a pop has a job, can buy a grain, a wine, and has a job we get +1. 
We can play after victory. 









