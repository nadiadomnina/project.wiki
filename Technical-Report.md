**Project Code Name:**  
Ingredients of Happiness

**Project Title:**  
Investigating possible causes of happiness and lack of happiness around the world

**Team Member Names:**  
Nadia Domnina  
Vinay Patel  
Hanna Song  
Vincent Vo

**Affiliation:**  
Info 201: Technical Foundation of Informatics,  
The Information School,  
University of Washington,  
Autumn 2019

**Problem Situation:**  
The setting of our problem lies in the countries and individuals around the world making the general population, individuals interested in the happiness scale, and governments the stakeholders of our problem. Furthermore, the direct stakeholders would be governments of countries as they would use and interact with this information to make changes that they see fit as well as those individuals interested in the happiness scale because they would use the information to boost their own lives. Indirect stakeholders would be the general population of every country as they will not interact or use this information, but nonetheless still are affected. The values and tensions included in this research are all the important country characteristics in play that help determine the happiness score of a single country. Since our situation is determining levels of happiness, there is not necessarily a policy element that exists, but there could be ethic elements such as how happiness is calculated and what determines who is happy.  In using the Envisioning Cards to address the ethical considerations of our work, the card of “Crossing National Boundaries” conducts a point where different nations abide by different rules, customs, and infrastructure that may have influenced the results of the data set and therefore their placement on the happiness scale. Some countries may have to rely heavily on being an exporter for the agricultural crops while others have the luxury of money to buy from these agriculture dependent nations. “Political Realities” is another card that can be employed where it talks about how countries run a different political system that may influence how individuals interact with the features of happiness, as happiness levels may differ in countries that have a stable government system in place as opposed to other countries that do not. Other general works that have been done that claim to help improve happiness levels are reading books that have accumulated information on ways to be happy based on experimental results, as well as seeing a professional therapist/psychologist. We care about this problem and are motivated to take initiative as happiness is a huge part of the reason why we live our lives and do the things we love.

**What is the problem?**  
As a group, we identified the fact that all countries have different levels of happiness. We also deduced that happiness is caused by a plethora of different things. The problem that our group would like to understand is how, why, and what things contribute to different happiness levels all around the world. We will research which specific factors link together countries (and thus people) with similar happiness levels.

**Why does it matter?**  
This study matters because we want to be able to provide a possible explanation for what causes some people to be happier than others. We want to know if there is just one reason of many. This research could give governments an insight into how to improve the happiness of their people or give people insights about where else in the world they might be happier. 

**How will it be addressed?**  
We will address our problem situation by researching different country characteristics and comparing these factors to the happiness rank of each country. We will group and analyze certain countries with similar countries statistics such as GDP, health, employment, and life expectancy; and create data visualizations such as scatter plots (with regression line) as well as heat maps to visualize what it means to be happy. We will be taking into account data from multiple years in order to best organize our results. And the audience of our work is targeted towards the general populations as well as governments. 

**Research Questions:**  
What effect do different country characteristics have on people’s happiness? Is country happiness calculated based on the same characteristics as other countries, or does each country have a different set of characteristics leading to its happiness?

**The data set(s):**  
(1) Name: World Happiness Report
Description: This dataset shows the happiness rank and scores of 155 countries along with many columns describing the numerical characteristics of those countries across three years (2015, 2016, 2017). For example GDP, family size, government satisfaction, etc.  
Creator: This data set was released by the organization of “Sustainable Development Solutions Network”, but they gathered their data from the Gallup World Poll.  
Why was it created?: Their inspiration to create this data set was to answer these questions: “What countries or regions rank the highest in overall happiness and each of the six factors contributing to happiness? How did country ranks or scores change between 2015 and 2016 as well as the 2016 and 2017 reports? Did any country experience a significant increase or decrease in happiness?”; with the addition of using the Dystopia Residual metric.  
Access Location: We were able to access this data set from the kaggle database (presented in quiz section).  
Link: https://www.kaggle.com/unsdsn/world-happiness#2017.csv  
Observations: The observations in this data set are the numbers of ranks on the happiness scale, which add up to 155.  
Variables/Attributes: The total number of variables in this data set is 12, where the variables provide information that factor into the happiness scale such as Family, Health, Trust in Gov., etc.  
Size of data set: This data set in particular is made up of 155 rows and 12 columns.  
People: This data set does not represent any individual.  

(2) Name: Country Statistics - UNData
Description: This dataset shows more characteristics of different countries. We will be able to combine the above dataset with this one to only see the countries that we have a happiness score for. By adding this dataset we will have more characteristics to examine.  
Creator: This data set was released by SRK, but they extracted the information from the UNData website.  
Why was it created?: Their inspiration to create this data set was because they were on the lookout for various economic indicators/statistics of specific countries, as part of Data Science for Good: Kiva Crowdfunding. With this, they wanted a data set that would provide analysis for a visual representation of the different characteristics in different countries, as well as how Kiva loans are distributed based on these characteristics.  
Access Location: We were able to access this data set from the kaggle database (presented in quiz section).  
Link: https://www.kaggle.com/sudalairajkumar/undata-country-profiles  
Observations: The observations in this data set are the numbers that refer to countries listed in alphabetical order, which add up to 229.  
Variables/Attributes: The total number of variables in this data set is 50, where the variables provide information such as Employment rates, Food Production, GDP, etc. for each observation (country).  
Size of data set: This data set in particular is made up of 229 rows and 50 columns.  
People: This data set does not represent any individual.  

In describing the strengths and weaknesses of our data set, one strength that our data set presents is the fact that it is reshaped and combined in a manner that is clear and readable. Users can easily locate what values refer to what country without any confusion. However, a possible weakness for our data set is the fact that all the characteristics that are presented in our data set may not be every single factor that goes into calculating a country’s happiness level; as these characteristics are what we feel are the most important and influential. The Envision Cards “Choose Desired Values” and “Consider Key Values at Stake” clarifies the strengths and weaknesses of our data set as they touch on how users and systems deliberately choose certain (desired) values that support the specific areas of interest, which we have done when we organized/combined our data sets into one. They also bring up the idea of  how systems can focus key values but also how those values can mask other characteristics (values). For example, variables in our data set such as Freedom and Generosity are values we chose to include in our final data set, but what goes into the calculation of these characteristics? So those values are hindered from the data set because we are more focused on other indicators of happiness.

Data wrangling/manipulation: Since one of our data sets contained the happiness scale with characteristics and the other had additional characteristics relating to countries, we decided to reshape our information through a “left join”  of the second data set into the first (based on countries), as this would allow us to further analyze countries in relation with the happiness scale using characteristics/indicators from both data sets. So in our final, joined data set, we have 155 observations with the addition of 62 variables that describe these observations.

**Information visualizations**  
When determining our approach for visualizing our data sets to see “What effect do different country characteristics have on people’s happiness?”, we split the characteristics of happiness into 4 distinct categories of Trust in Government, GDP, Health, and Employment. For each characteristic, we analyzed the happiness score and the components of the characteristics using a scatter plot and examined the correlation between that was plotted with a general trend line. Another information visualization that we determined was effective in this research area were heat maps. For these maps, we compared the information that was analyzed by displaying the information on a world map with each country having a different variant of the same color which refers to the data in each aspect of happiness. This information map helps us visualize the information that we computed in a way that clearly shows the comparison of happiness between each country on the map.

**Technical description of Shiny application**  
Our shiny application title banner is called “Happiness Report”, with a navigation bar that contains 8 different tabs of information and/or analysis. For the main page, there will be an introduction paragraph regarding the question “What Makes Us Happy?”, with a heat map that shows the happiness scores amongst the countries; and within this drop down menu, a user can select heat maps for the four different aspects that we chose to analyze happiness with. The next tab will contain background information as well as our research question, with the next 4 tabs each showing a scatter plot  and their respective analysis paragraph relating to the four aspects of GDP, Health, Economy, and Government Trust. Next, we have a conclusion page where we talk about which factor turned out to be most relevant to happiness and inferences about why and how this information can help people. And finally, we have an “About Us” tab where we display information regarding the members of our group. In the process of making the shiny app, we loaded our data through a .csv file, and the major libraries that we used were shiny, dplyr, stringr, knitr, tidyr, ggplot2, maps, leaflet, ggmisc, and plotly. In terms of organization, we first all worked on our separate R file (one for each characteristic of happiness), and then combined the code into an analysis.R file. From there, were able to sort our code into a server.R file and reference it when we were determining how to layout our information on the shiny application in the ui.R file. Lastly, we will be using our analysis, based on our information visualizations to answer questions that relate to which characteristic of happiness were most relevant and why.

**Conclusion**  
In summation, a strength of our project is that our shiny application and information visualizations displayed are neatly organized within the tabs and drop down menus, which allows for an easy user experience. Users can clearly navigate through our application and find the information that they desire such as certain plots and graphs with their respective analysis. However, one weakness that we believe our project is accountable for is the lack of variety of plot types, as our project really only contains heat maps and scatter plots. The main lessons that we learned in terms of the information is that happiness is a diverse calculation, which means that there are many different aspects that goes into calculating happiness even if they all do not relate to one another. Every country operates differently, has its own strengths and weaknesses, which are all accounted for through the aspects of happiness. In terms of the actual building process, the main things we learned was how to work with multiple data sets, manipulate that data towards our project, and use files such as server and ui to upload and display our findings on a shiny application. Finally, we believe that in the future, someone could indeed use our information for their professional work with happiness, and really analyze further the causation of happiness, possibly providing that information towards governments or governmental secretaries of countries to improve the happiness of their civilians. As mentioned before, happiness is one of the most important factors on why we as humans live and engage in activities that we love, as it is the drive of happiness that helps us through our daily lives. 

**References**  
Articles:  
(n.d.). Ranked the 30 countries where expats are happiest. Retrieved from https://www.msn.com/en-us/travel/tripideas/ranked-the-30-countries-where-expats-are-happiest/ss-AAIyegX.  
Hills, T., Seresinhe, C. I., Sgroi, D., & Proto, E. (2019, October 17). What the last 200 years of human history tells us about finding happiness. Retrieved from https://qz.com/1730114/200-years-of-history-show-us-how-to-measure-happiness/.  

Data sets:  
Sustainable Development Solutions Network. (2017, June 14). World Happiness Report. Retrieved from https://www.kaggle.com/unsdsn/world-happiness#2017.csv.  
Srk. (2018, March 1). Country Statistics - UNData. Retrieved from https://www.kaggle.com/sudalairajkumar/undata-country-profiles.  

**Appendix 1: Data Dictionary**  

| Variable Name | Description | Data Type | Measurement Type |
| ------------- |-------------|-------------| ------------- |
| Country | Refers to 1 of the 155 countries in the data set | Discrete | Nominal |
| Happiness.Score | A metric measured in 2016 by asking the sampled people the question: "How would you rate your happiness on a scale of 0 to 10 where 10 is the happiest" | Continuous | Interval |
| Happiness.Rank | A numeric rank based on the happiness score | Discrete | Ordinal |
| Freedom | How much freedom those individuals/that country has | Continuous | Ratio |
| Trust..Government.Corruption. | A value used to represent the amount of trust a country has in its government | Continuous | Ratio |
| Economy..GDP.per.Capita. | The GDP per capita for each country | Continuous | Ratio |
| Health..Life.Expectancy. | The expected life expectancy for individuals in a particular country | Continuous | Ratio |
| Unemployment....of.labour.force. | The percentage of those unemployed in the labour force of a country | Continuous | Ratio |
| Employment..Agriculture....of.employed. | The percentage those employed in agriculture | Continuous | Ratio |
| Employment..Industry....of.employed. | The percentage those employed in industry | Continuous | Ratio
| Employment..Services....of.employed. | The percentage those employed in services | Continuous | Ratio

**Appendix 2: Reflections**  
Nadia: It’s been really interesting to learn how to make interactive websites. I’ve always wondered how exactly pushing a button causes a new page to open, and learning Shiny really gives a good foundation to understanding the process. However, it’s still a shortcut- how would you do it without shiny? What programs can you use? I would like to learn that as well. What I would do differently is from the very start of the project figuring out what elements are going to be repeated so that instead of copying and pasting the code multiple times I could have a function to do the work for me. Overall splitting up the work between team members once a week and coming together the following week is really effective to getting things done as a team! The process has been pretty positive and non stress inducing.

Vinay: This project has been really helpful in utilizing the skills we learned this quarter. Cumulating all the skills and working to create a real, live working application has helped me learn the real value of data wrangling and data manipulation. I found being able to edit datasets and create accurately depicting visuals a very satisfying part of this project since it allowed me to see the power of simple information which can be turned into something complex. On the other hand, I found that combining code and having multiple people work on one piece of code was frustrating in terms of getting used to collaboratively coding.
In the future, I would suggest the idea of creating branches so everyone can work together more efficiently. Overall, this project helped me visualize the skills needed to be an efficient and mature coder in terms of using the best methods to minimize bugs and maximize efficiency. It allowed me to work with a team to uniquely create our own app and innovate on our own platform. Lastly, it allowed me to think about how I want users/ viewers to think thus changing the way I think about the way I code and innovate.

Hanna: This is project is a step forward to use our data wrangling and manipulating skills learned from the class. It gave me an insight of how we can use our skills, and collaborate with others in the real world. Personally, this project is helpful for me to build knowledge about how we can use various datasets into data analysis. This would be a starting point for me to use skills from class, and use them into various fields in the future. As my future plan as a data analyst, this project can be a first step of being collaborate with others as a team, and understanding what data analysis means. For this project, we are using scatterplots, and maps for analyzing our data, in the future, I would like to use other data individualization such as making an odd ratios for the data. Collaborating as a team for the project lead me how to think differently for manipulating, and analyzing the data.
Our team had a great collaboration together as a team, which is a great experience for using our knowledge from the class into a being a real coder.

Vincent: Overall, this project has taught me so much in the realm of the coding language R and the use of shiny applications to make interactive websites. It was really interesting to be able to break the surface and learn/understand the basics of making these types of websites as well as learning to navigate our way through Github in a group collaboration setting. Something that I found satisfying was when we got our shiny app up and running, with each tab being able display the different visualization graphs that we also made from the data sets. However, this satisfaction would not have been possible if it weren’t for the frustrations of sorting our codes into files such as server and ui, as well as the early complications we encountered when we tried to push and commit our codes to the same file. Something that I would do differently in future projects would actually use the Github Desktop version as the main method of committing and pushing files into our repository since this relieved us of our early frustrations. All in all, this project has helped me grow as a coder, figuring out which ways to best implement sections of code that would not only work, but also be readable for those examining our code. It has also allowed me to think about the task at hand and really figure out ways to debug and overcome problems. Finally, being able to work and code in a group setting has really opened up many different points of views when it comes to coding and being a coder, as it has been a great experience collaborating with my groupmates!

**Appendix 3: Use of Envisioning Cards**  
In total, we used six of the Envisioning Cards to help address and clarify aspects of our report. We first used the “Direct Stakeholders” and “Indirect Stakeholders” cards to establish who our stakeholders for our project were and why. We then employed the cards of “Crossing National Boundaries” and “Political Realities” to give light to the ethical considerations of our work such as how happiness is calculated or who determines the level of happiness. Finally, we referred to the cards of “Choose Desired Values” and “Consider Key Values at Stake” to make clear of the strengths and weaknesses of our project and why we chose to do organize our data in a certain way.
