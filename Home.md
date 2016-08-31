# Advisor Service
The Advisor Service gives an advice to the user about the fitness, the weight and the meals.

## WSDL location  
``` https://idesmm-advisor.herokuapp.com?wsdl ```  

#Objects
The webservice uses the *Person* and *Measure* objects defined by the 
[Healthprofile Storage Service](https://github.com/introsde-mmascotti/healthprofile_storage_service/wiki#the-objects) and the *Recipe* object defined by the [Recipe Service](https://github.com/introsde-mmascotti/recipe_storage_service/wiki#recipe).

#Methods
``` String getFitnessAdvice(Integer person_id) ```  
Returns an advice of the fitness for the person identified by *person_id*. The fitness advice is given based on the PAL factor history of the last week.

``` String getWeightAdvice(Integer person_id) ```  
Returns a weight advice for the person identified by *person_id*. The weight advice is given based on the body mass index (BMI). See: https://en.wikipedia.org/wiki/Body_mass_index

``` Double getRecommendedIntake(Person p) ```  
Returns the recommended calory intake for the person *p*.  

``` String getMealAdvice(Person p, List<Recipe> meals) ```  
Returns a meal advice for the person *p* and the *meals* the person intends to consume in a single day. The advice is given based on the physical activity and the body mass index. If the body mass index is to high, the daily intake is reduced.