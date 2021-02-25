# This is the wiki page for the ICP6 work

This ICP i've not only learned more about typescript but, also learned about child and parent component communication in angular and also used angular decorators for passing values from parent component to child component and similarly from child component to parent component. Apart from these also used http library for fetching data from the api's.

The API's used are foursquare for fetching information of locations. And Edamam API for fetching the recipe information. Also implements components to break the application into pieces for flexibility.

1. The below image display the html code with bootstrap classes which displays searchbar and Recipe information

![searchabr](https://github.com/RayalaAneesh/Web-Mobile-Computing/blob/master/ICP6/Documentation/Images/SearchBar%26Recipe.png)

2. Location information is displayed in the below image that is information that we are going to get from the return values from the function **getVenues**

![location](https://github.com/RayalaAneesh/Web-Mobile-Computing/blob/master/ICP6/Documentation/Images/LocationCode.png)

3. Typescript code in which the below image is all of declarations and library imports **HttpClient** was imported from http module which is used to call the api to get the information.

![Declarations](https://github.com/RayalaAneesh/Web-Mobile-Computing/blob/master/ICP6/Documentation/Images/Declarations.png)

4. Api's information here  in the below image api's are called and data obtained from that are looped using the **map()** and the values from the individual item are fetched and returned which are used in the searchbar html component for displaying.

![bothapi's](https://github.com/RayalaAneesh/Web-Mobile-Computing/blob/master/ICP6/Documentation/Images/BothAPI's.png)

5. This is another of calling the api which we use decorators to transfer the output from the child component to the parent componet. Also we are using the **params** to pass the additional components.

![another](https://github.com/RayalaAneesh/Web-Mobile-Computing/blob/master/ICP6/Documentation/Images/Another%20Way.png)

# OUTPUTS

1. Home screen when application was executed using **npm start** or **ng serve --open** 

![Home](https://github.com/RayalaAneesh/Web-Mobile-Computing/blob/master/ICP6/Documentation/Images/Home.png)

2. PC view of the application when user enters the search item.

![PCview](https://github.com/RayalaAneesh/Web-Mobile-Computing/blob/master/ICP6/Documentation/Images/PCView.png)

3. Tablet view

![Tablet](https://github.com/RayalaAneesh/Web-Mobile-Computing/blob/master/ICP6/Documentation/Images/Tablet.png)

4. Mobile View

![Mobile](https://github.com/RayalaAneesh/Web-Mobile-Computing/blob/master/ICP6/Documentation/Images/Mobile.png)
