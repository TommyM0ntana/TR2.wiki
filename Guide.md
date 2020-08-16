# How to create basic Ruby on Rails setup application with React.
<br>

![](https://miro.medium.com/max/1920/1*PFEk9y9K_k5Ql58pC567-A.png)

## Step-1: Create rails app, controller and install webpack-react.

### Create rails new App

![](https://github.com/TommyM0ntana/TR2/blob/master/react-rails-images/step0.png)

###  Install webpack-react.

![](https://github.com/TommyM0ntana/TR2/blob/master/react-rails-images/step1.png)

     This Will add React JS library to your asset pipeline,
     Babel configuration, and all the Yarn dependencies.
     If you want to add both commands in one line starting new project:
     rails new rails-react-app --webpack=react

![](https://github.com/TommyM0ntana/TR2/blob/master/code17.png)




### Create controller Pages home

![](https://github.com/TommyM0ntana/TR2/blob/master/react-rails-images/step2.png)

### Setup the home to be the root of our App.
    In config/routes.rb  

![](https://github.com/TommyM0ntana/TR2/blob/master/step14.png)


###  Run the rails server.

![](https://github.com/TommyM0ntana/TR2/blob/master/react-rails-images/step5.png)

## Step-2: Setup React into the project.

### In app/javascript/packs create folder component and inside of it App.js file.
    In App.js add:

![](https://github.com/TommyM0ntana/TR2/blob/master/step12.png)


### Add  the javascript_pack_tag it to the views.
    In your head in app/views/application.html.erb 

![](https://github.com/TommyM0ntana/TR2/blob/master/react-rails-images/step6.png)

### Add the reference to your App component and you can clean it up a little bit as shown.
    In app/javascript/packs/hello_react.jsx:

![](https://github.com/TommyM0ntana/TR2/blob/master/step11.png)

### Refresh your server 

![](https://github.com/TommyM0ntana/TR2/blob/master/step16.png)

## Step-3: Have fun 🚀
<img src="https://ui-router.github.io/images/logos/react.png" width="120" alt="React Icons">

## 🤝 Contributing

Contributions, issues and feature requests are welcome!

And don't forget to check the rest of the documentation added as pages.



