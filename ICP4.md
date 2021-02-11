# This is a wiki page for ICP4

## Image hovering task.

Images are displayed into the box when mouse is on the image and the image needs to be off when mouse is out. For this task I've used javascript event listeners and took advantage of the two mouse events **mouseover** and **mouseout**. 

**HTML** for hovering task

![html_hover](https://github.com/RayalaAneesh/Web-Mobile-Computing/blob/master/ICP4/Documentation/Images/hover_html.png)

## There is no change in the **CSS** file as i was using the same one that is given to me in the class.

**JS** file for targeting the elements

Initially all the values that are needed are targeted using the querySelector() and stored in the variables. And eventlisteners for all the targeted variables are done and respective functions are called for displaying and removing images.

![target](https://github.com/RayalaAneesh/Web-Mobile-Computing/blob/master/ICP4/Documentation/Images/hover_target_elements.png)

Hovered functions

displayFunction() takes 2 parameters image and the text. image is displayed by targeting the **image** variable and modifying the style attribute and similarly same is done for the text.

![Hovered-Functions](https://github.com/RayalaAneesh/Web-Mobile-Computing/blob/master/ICP4/Documentation/Images/hover_functions.png)

### Output for the task-1

Initial screen when the html file is loaded.

![html_initial](https://github.com/RayalaAneesh/Web-Mobile-Computing/blob/master/ICP4/Documentation/Images/Hover_Inital.png)

After mouse in displayImage() is called by passing the image src value and alt values as parameters.

![hovered](https://github.com/RayalaAneesh/Web-Mobile-Computing/blob/master/ICP4/Documentation/Images/Hovered.png)

When mouse leaves offImage() is called and the background-image and text is set to "" or null.

![mouseout](https://github.com/RayalaAneesh/Web-Mobile-Computing/blob/master/ICP4/Documentation/Images/Mouse_Out.png)

# Task-2 is Github user finder.

**HTML** file for task-2

![html-file](https://github.com/RayalaAneesh/Web-Mobile-Computing/blob/master/ICP4/Documentation/Images/github_html.png)

**CSS** file for task-2

![css-github](https://github.com/RayalaAneesh/Web-Mobile-Computing/blob/master/ICP4/Documentation/Images/github_css.png)

**JS** images

1. This is about targeting the elements for the future use. And the 2 event listeners search and searchButton are used when users either tries to click the search button or when he hits the enter key. Those function calls the result() and passes the obtained return value to the html().

![js-targets](https://github.com/RayalaAneesh/Web-Mobile-Computing/blob/master/ICP4/Documentation/Images/Github_target.png)

2. The below image shows a function called **result** that is used for fetching the data from github users api by using the traditional javascript fetch() and returns the value.

![result](https://github.com/RayalaAneesh/Web-Mobile-Computing/blob/master/ICP4/Documentation/Images/github_result.png)

3. The html() it displays the data of the github user like his name, login name, joined date, github link, avatar. etc by the targeting a certain element from the html.

![html()](https://github.com/RayalaAneesh/Web-Mobile-Computing/blob/master/ICP4/Documentation/Images/github_html().png)

4. The below image contains a function notFound() that sets some values if there is no info of the user from api when searched.

![notFound()](https://github.com/RayalaAneesh/Web-Mobile-Computing/blob/master/ICP4/Documentation/Images/github_notfound.png)

# OUPUTS for github user finder. 

Task was responsive and is compatable to all devices.

1. HTML file when loaded.

![html-file](https://github.com/RayalaAneesh/Web-Mobile-Computing/blob/master/ICP4/Documentation/Images/Output1.png)

2. After searching 

These outputs display users github name,login name, avatar, github link, joined date etc.

![search](https://github.com/RayalaAneesh/Web-Mobile-Computing/blob/master/ICP4/Documentation/Images/Output2.png)

3. Another search of user.

![output3](https://github.com/RayalaAneesh/Web-Mobile-Computing/blob/master/ICP4/Documentation/Images/Output3.png)

4. Tablet view.

![Tablet](https://github.com/RayalaAneesh/Web-Mobile-Computing/blob/master/ICP4/Documentation/Images/Tablet.png)

5. Mobile view

![Mobile view](https://github.com/RayalaAneesh/Web-Mobile-Computing/blob/master/ICP4/Documentation/Images/Mobile.png)




