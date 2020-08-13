# How to create basic Ruby on Rails setup application with React.
![](https://miro.medium.com/max/1920/1*PFEk9y9K_k5Ql58pC567-A.png)


## Step-1: Create rails app, controller and webpack-react.

### Create rails new App

![](https://github.com/TommyM0ntana/TR2/blob/master/react-rails-images/step0.png)


### Create controller Pages homepage

![](https://github.com/TommyM0ntana/TR2/blob/master/react-rails-images/step2.png)


### Setup the homepage to be the root of our App.
    In config/routes.rb  

![](https://github.com/TommyM0ntana/TR2/blob/master/react-rails-images/step10.png)


###  Install webpack-react, Adding React JS library to your asset pipeline.

![](https://github.com/TommyM0ntana/TR2/blob/master/react-rails-images/step1.png)


###  Run the rails server.

![](https://github.com/TommyM0ntana/TR2/blob/master/react-rails-images/step5.png)

## Step-2: Setup React into the project.

### In app/javascript/packs create folder component and inside of it App.js file.
    In App.js add:

![](https://github.com/TommyM0ntana/TR2/blob/master/react-rails-images/step7.png)


### Add the react_component view helper that comes with into the head of your layout file.
    In app/views/homepage.html.erb

![](https://github.com/TommyM0ntana/TR2/blob/master/react-rails-images/step6.png)



### Add the reference to your App component and you can clean it up a little bit as shown.
    In app/javascript/packs/hello_react.jsx:

![](https://github.com/TommyM0ntana/TR2/blob/master/react-rails-images/step11.png)

## Step-3: Have fun 🚀
<img src="https://rawgit.com/gorangajic/react-icons/master/react-icons.svg" width="120" alt="React Icons">



