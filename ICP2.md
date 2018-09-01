**Name:** Nikitha Pateel
**Team: **3-2
**Objective :** To develop an application to view the weather details of city for 5 hours by giving city and state code as input.
**Input Parameters : **State Code and City
**Output :** temperature and weather for next 5 hours.

**HTMP-PAGE-Code is below:**

<html>
<head>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.4.4/angular.min.js" type="application/javascript"></script>
    <script src="weather_response.js"></script>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.2.1/jquery.min.js"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js"></script>
    <link rel="stylesheet" href = "Weather_Style.css">
    <title>Weather Report</title>
</head>
<body>
<h1 style = 'margin-left: 10px'> Weather Report</h1>
<div ng-app="weather" ng-controller="weatherctrl">
    <span class = 'weatherstyle'> StateCode:</span> <input type="text"  ng-model="Statename" required/>
    <span class = 'weatherstyle'> City:</span> <input type="text"  ng-model="Cityname" required/><br> <br>
    <span class = 'weatherstyle'></span> <button id="btn" ng-click="getWeather() "> Show Weather </button>
    <br/>
    <br/>
    <div style = 'margin-left: 10px'>
        {{current_temp}}
        {{current_weather}}
        <img src = "{{current_weather_icon}}"/>
    </div>
    <div  style = 'margin-left: 10px' ng-repeat="t in [0,1,2,3,4]">
        <div ng-show="visible">
             Weather at {{n[t].FCTTIME.civil}}  is {{n[t].temp.english}} F
            {{n[t].condition}}
            <img src="{{n[t].icon_url}}"/>
        </div>
    </div>
</div>
</body>
</html>
In the above code created the text boxes to give the inputs and button to retrieve data with on-clink event.Added CSS class to give the styling to the page.
The output from the js file is displayed in this HTML page.

**JS-Code:**

angular.module('weather',[])
    .controller('weatherctrl', function($scope, $http) {
        $scope.visible = false;
        $scope.getWeather = function() {
           $scope.visible = true;
            $http.get('http://api.wunderground.com/api/4bbbc25f4f5946dd/hourly/q/'+$scope.Statename + '/'+$scope.Cityname+'.json').success(function(data) {
                console.log(data);
                $scope.n = data.hourly_forecast;
            })
            this.currentweather();
        }
        $scope.currentweather = function () {
            $http.get('http://api.wunderground.com/api/4bbbc25f4f5946dd/conditions/q/'+$scope.Statename + '/'+$scope.Cityname+'.json').success(function(data) {
                console.log(data);
                $scope.current_temp = "Current Weather " + data.current_observation.temp_f + " F ";
                $scope.current_weather = data.current_observation.weather;
                $scope.current_weather_icon = data.current_observation.icon_url;
            });
            }
    });

In the above js code a function has been called from the HTML page to call the URL and get response from the URL is being sent to HTML to display the output.

CSS- Code

.weatherstyle{
    margin-left: 10px;
    font-size: medium;
    font-weight: bold;
}

In the above code implemented the css class which can be used in the HTML page to style any of the parameters.

![Weather_webpage](https://github.com/NikithaPateel/CS5551_ICP_TEAM_3-2/blob/master/CA5551_ICP2_NikithaPateel/Input.PNG)

![Weather-Denver](https://github.com/NikithaPateel/CS5551_ICP_TEAM_3-2/blob/master/CA5551_ICP2_NikithaPateel/Weather%20of%20Denver.PNG)

![Weather-Kansas](https://github.com/NikithaPateel/CS5551_ICP_TEAM_3-2/blob/master/CA5551_ICP2_NikithaPateel/weather%20of%20Kansas.PNG)


