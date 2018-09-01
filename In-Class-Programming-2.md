## Team Details
* Veeresha M Thotigar ; Class Id 53
* Sai Sampath Kumar ; Class Id 41

## Objective
The main purpose of this is to, 
1. Learn how to use HTML5, CSS3, Bootstrap, Angular JS to create a web application
2. How utilize/hit Restful API's using angular $http module and load/parse the results into the web application.

## Approach
We have used bootstrap framework to create the layout and Angular JS to create single page application.
1. Created the outline of the web application.
2. Using HTML5 and Bootstrap created static page.
3. Using Angular JS $http module fetched the hourly weather forecast for specified inputs.
4. Parsed and Displayed the output in standard format.

Below screenshot shows how the launch screens look,
![Home Page](https://github.com/veereshthotygar/CS5551_team_1-2_ICP/blob/master/ICP_2/docs/1.homeScreen.png)

## Input
* Case failure : Giving the wrong inputs; State=MO, City=Kansasaasasas City( Unidentified City name/Misspelled city name ).
* Case success : Giving the right inputs; State=MO, City=Kansas City

## Output
* Case failure : for wrong inputs, Observe error message in red box.
![error](https://github.com/veereshthotygar/CS5551_team_1-2_ICP/blob/master/ICP_2/docs/2.error.png)
* Case success : for right inputs, Observe the right pane with next 5 hours forecast.
![success](https://github.com/veereshthotygar/CS5551_team_1-2_ICP/blob/master/ICP_2/docs/3.success.png)

## Code Explanation

* Below screenshot has the logic of input form,

![input form](https://github.com/veereshthotygar/CS5551_team_1-2_ICP/blob/master/ICP_2/docs/4.codeInputs.png)

here ng-model binds the input values from view to controller and getWeather() invokes the javascript function.

* Below screenshot has the javascript logic,

![logic](https://github.com/veereshthotygar/CS5551_team_1-2_ICP/blob/master/ICP_2/docs/5.codeLogic.png)

here getWeather function concatenates the input values with api url; fetches the data and assigns the success/failure date to the $scope variables.

* Below is the screenshot of logic how to parse the results,

![display](https://github.com/veereshthotygar/CS5551_team_1-2_ICP/blob/master/ICP_2/docs/6.codeDisplay.png)

here we used the ng-repeat directive to iterate over the array of results.

## Conclusion
After completing this ICP, I learnt how to design and develop single web application.

## References
API reference : _http://api.wunderground.com/api/4bbbc25f4f5946dd/hourly/q/state code/cityname.json_