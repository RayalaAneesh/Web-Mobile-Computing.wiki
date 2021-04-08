# Wiki page for ICP10 work

This ICP helps in understanding how to use API'S in the mobile applications. 

# TODO

1. The main task of this ICP is display a list of earthquakes with information.
2. When user clicks on a particular item in the list he needs to be redirected to the web browser displaying the information about that particular earthquake.
3. All the information is in the three TODO instructions in the QueryUtils.java and two more TODO instructions in the EarthquakeActivity.java and AndroidManifest.xml to complete the functionality.

**USGS** = [API USED](https://earthquake.usgs.gov/fdsnws/event/1/)

1. In the below image a url get request was made and connection was established and the data obtained is stored in the stringBuilder which is later converted to string and stored in json response which is also parsed later.

![QueryFetcher](https://github.com/RayalaAneesh/Web-Mobile-Computing/blob/master/ICP10/Documentation/queryFetcher1.png)

2. Parsing json response

![JSON PARSER](https://github.com/RayalaAneesh/Web-Mobile-Computing/blob/master/ICP10/Documentation/QueryFetcherJSONParser.png)

3. EarthquakeActivity

![EarthQuakeActivity](https://github.com/RayalaAneesh/Web-Mobile-Computing/blob/master/ICP10/Documentation/EarthQuakeActivity.png)

4. Activity on create

![onCreate](https://github.com/RayalaAneesh/Web-Mobile-Computing/blob/master/ICP10/Documentation/ActivityOnCreate.png)

5. Activity Background

![background](https://github.com/RayalaAneesh/Web-Mobile-Computing/blob/master/ICP10/Documentation/ActivityBackground.png)

# OUTPUTS

1. Initial Screen when app is loaded which displays the list of earthquakes

   ![Output1](https://github.com/RayalaAneesh/Web-Mobile-Computing/blob/master/ICP10/Documentation/Output1.png)

2. When user clicks on a link he will be transferred to the webpage displaying all the information about that particular data.

   ![Output2](https://github.com/RayalaAneesh/Web-Mobile-Computing/blob/master/ICP10/Documentation/Output2.png)

