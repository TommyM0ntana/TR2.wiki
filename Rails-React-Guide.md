# How to create basic Ruby on Rails setup application with React.
![](https://miro.medium.com/max/1920/1*PFEk9y9K_k5Ql58pC567-A.png)


## Step-1: Work Environment

### Create rails new App

![](https://github.com/TommyM0ntana/TR2/blob/master/app/assets/images/analogy.png)


### Create controller Pages homepage

![](https://github.com/TommyM0ntana/TR2/blob/master/app/assets/images/analogy.png)


### Setup the homepage to be the root of our App.
    In config/routes.rb  

![](https://github.com/TommyM0ntana/TR2/blob/master/app/assets/images/analogy.png)


###  Install webpack-react, Adding React JS library to your asset pipeline.

![](https://github.com/TommyM0ntana/TR2/blob/master/app/assets/images/analogy.png)


###  Run the rails server.

![](https://github.com/TommyM0ntana/TR2/blob/master/app/assets/images/analogy.png)


###  in app/javascript/packs create folder component and inside of it App.js file.
In App.js add:

![](https://github.com/TommyM0ntana/TR2/blob/master/app/assets/images/analogy.png)


###  Add the react_component view helper that comes with into the head of your layout file.
 app/views/homepage.html.erb

![](https://github.com/TommyM0ntana/TR2/blob/master/app/assets/images/analogy.png)



### Add the reference to your App component and you can clean it up a little bit as shown.
  app/javascript/packs/hello_react.jsx:

![](https://github.com/TommyM0ntana/TR2/blob/master/app/assets/images/analogy.png)






