Welcome to the Webproject-exam wiki!

# Web and Mobile Programming
## Project 1
## BetterFit!!

### Team 11
Hari Yadav (43)
Ashish Sharma (44)
Sreevalli Tata (38)
Ben Teig (39)

## Introduction

### Motivation and significance :
These days people are suffering from obesity due to the current unhealthy habits like eating readymade foods, less physical activities and mental stress. To keep the health in track people start using nutrition tracking tools like MyFitnessPal, LoosIt, Fact secret and many more apps out there. Most of these apps are free for users with the basic feature which is not very friendly to track as per user needs. That's why we decided to create a web based application, BetterFit, to provide a user friendly UI to track their intake and also get suggestions if multiple choices are available. We are also trying to provide all the features for users for free as a basic feature for our app.

### Objective:
Our objective is to provide a user friendly app to the customer for free to fulfill their nutrition tracking needs. The application should also serve as an educational tool to get informed about nutrition.

### About the Project:
Our project is a web application that allows registered users to search and get nutritional values of food. The emphasis of the project is to make it easy for users to be able to compare multiple food products to be able to make choices according to their needs.

## Features:
The homepage UI is created in Angular and allows users (via the registration component) to sign up using their email address and password which is then stored in a database using MongoDB. Once signed up the user has a few options that they may use to get relevant information. Our project features an easy to navigate menu and includes a cheat sheet section which lists the 3 macros (Carbs, Proteins and Fats) and some of the most searched food items within those categories and gives a detailed explanation about the nutrition, benefits, safety information about these ingredients.  
The user may use the clickable compare function to compare the listed protein sources like protein powder and protein bars and compare different products available that contain that specific type of protein. Our web application makes use of the EDAMAM API to be able to give users a much more detailed nutrition breakdown of ingredients and logged recipes.

## Workflow:
The inception of the project started with an idea to give users the ability to sign up with our web app to get access to the information. The app was divided into 4 pages:

1. **Home**: This page is used to greet users and direct them to the Registration component to allow users to register using an email address and password which is then stored in a database, a form is used for the purpose of collecting information.
2. **Cheat Sheet**: This page is a learning resource which has links to information and recipes regarding some common food sources within each category. A drop down menu is used to pick from these categories which includes proteins, fats and carbs. 
3. **Macros**: This page integrates the USDA API for users to input food into a search bar and to get the nutritional breakdown of that food in terms of macro nutrients (i.e. macros). 
4. **Protein**: This page also makes use of an API to allow the user to compare a few sources of proteins to be able to see what meets their needs. The page uses a check box menu to compare between the provided options. Whenever a user checks one of these options they are provided with a list of products available in the market. They are also provided with information about the ingredients and nutrition to make it easy for the user to make choices according to their nutritional preference.

## Important Code Snippets
![image1](https://user-images.githubusercontent.com/39749061/86430623-63a54000-bcb8-11ea-96e3-980c06891fcd.png)

**Cheat Sheet** - HTML Drop Down Links

![image11](https://user-images.githubusercontent.com/39749061/86430626-643dd680-bcb8-11ea-8c2c-a6f824de259a.png)

**Macros**- API Request

![image9](https://user-images.githubusercontent.com/39749061/86430625-643dd680-bcb8-11ea-9784-e4d198e0704e.png)

**Macros**- Conditionally output nutrient list of API results

![image14](https://user-images.githubusercontent.com/39749061/86430627-64d66d00-bcb8-11ea-9792-83c320248d90.png)

**Registration**- Logs user information to MongoDB

![image4](https://user-images.githubusercontent.com/39749061/86430624-643dd680-bcb8-11ea-94dd-7ec9e98e4e0c.png)

**Protein Search** - API request


## Working Screens

![image2](https://user-images.githubusercontent.com/39749061/86430834-d31b2f80-bcb8-11ea-9d63-8eea84495d1f.png)

**Home Page** - Users can sign up for the site or navigate to other pages.

![image13](https://user-images.githubusercontent.com/39749061/86430846-d57d8980-bcb8-11ea-9321-1a51648e4447.png)

**Registration Form** - Initial

![image8](https://user-images.githubusercontent.com/39749061/86430843-d4e4f300-bcb8-11ea-8da1-ce7d018e1e5e.png)

**Registration Form** - Once filled out, the Submit button logs values to MongoDB.

![image12](https://user-images.githubusercontent.com/39749061/86430845-d57d8980-bcb8-11ea-9a4d-e196f65a5dba.png)

**Registration**- Preview of registration collection in betterfit database

![image6](https://user-images.githubusercontent.com/39749061/86430841-d44c5c80-bcb8-11ea-8f86-947050ec9422.png)

**Cheat Sheet** - Initial

![image5](https://user-images.githubusercontent.com/39749061/86430838-d3b3c600-bcb8-11ea-8fe2-0f3b4cec995f.png)

**Cheat Sheet** - In action

![image10](https://user-images.githubusercontent.com/39749061/86430844-d4e4f300-bcb8-11ea-918d-4dfea5136ab9.png)

**Cheat Sheet** -When an item in the drop down is clicked on, a link to a related recipe is opened.

![image15](https://user-images.githubusercontent.com/39749061/86430847-d57d8980-bcb8-11ea-928b-3846f162e5c2.png)

**Macros**- Initial

![image7](https://user-images.githubusercontent.com/39749061/86430842-d4e4f300-bcb8-11ea-9809-2d22f0b671c7.png)

**Macros** - After the search button is pressed, macros for the searched recipe are returned.

![image3](https://user-images.githubusercontent.com/39749061/86430836-d3b3c600-bcb8-11ea-914a-3138c493f313.png)

**Protein Search** - After selecting checkboxes, the appropriate foods, ingredients, and nutritional information is returned.

## Work Sharing:
We divided the work among our team in order to best complete the project. The general distribution is as follows:
1. Hari - Report design, MongoDB implementation, slideshow review
1. Ashish - Report design, Slideshow contributions
1. Sreevalli - UI design, MongoDB implementation
1. Ben - API requests/response handling, slideshow design, report review

## Issues:
One issue concerned the conditional output of the protein search API call. Here, we wanted to output a maximum of 5 ingredients. However, not every food item had that many, so referencing the ingredient list solely by index led to â€œproperty undefinedâ€ errors. 
This was remedied by using the structural *NgIf attribute. If the item index existed, it was output on the HTML template. 

## Conclusion:
BetterFit offers an easy to navigate interface to guide users to helpful resources and information concerning their health. The app can be a great resource for people who are just starting out and for those that know about nutrition and need a tool to help them make healthy choices.

## References 
* GitHub:
  * https://github.com/Sreevallitata/Webproject-exam
* API:
  * https://developer.edamam.com/
  * https://fdc.nal.usda.gov/api-guide.html
* Websites: 
  * https://www.allrecipes.com/recipes/659/meat-and-poultry/chicken/chicken-breasts/
  * https://www.epicurious.com/expert-advice/dessert-recipes-with-egg-whites-gallery/
  * https://www.mensjournal.com/food-drink/best-healthy-lean-beef-recipes/
  * https://paleogrubs.com/bison-recipes/
  * https://www.thedailymeal.com/best-recipes/turkey-bacon/
  * https://www.goodhousekeeping.com/food-recipes/g4212/best-greek-yogurts/
  * https://www.modernhoney.com/best-homemade-one-hour-whole-wheat-bread/
  * https://www.tasteofhome.com/collection/healthy-brown-rice-recipes/
  * https://fitfoodiefinds.com/the-50-best-oatmeal-recipes-on-the-planet/
  * https://www.cookinglight.com/food/in-season/cooking-with-corn/
  * https://www.healthline.com/nutrition/20-healthiest-fruits/
  * https://cookieandkate.com/category/food-recipes/salads/
  * https://www.cookinglight.com/cooking-101/essential-ingredients/healthy-squash-zucchini/
  * https://bodynutrition.org/maple-syrup/
  * https://www.acouplecooks.com/delicious-sweet-potato-recipes/
  * https://www.loveandlemons.com/avocado-recipes/
  * https://www.ambitiouskitchen.com/ak-round-up-10-homemade-nut-butter-recipes/
  * https://time.com/5342337/best-worst-cooking-oils-for-your-health/
  * https://www.cookinglight.com/food/recipe-finder/goat-cheese-recipes
  * https://www.tasteofhome.com/collection/quinoa-recipes/
  * https://recipes.sparkpeople.com/great-recipes.asp?food=skim+milk
  * https://www.allrecipes.com/recipes/17672/ingredients/whole-grains/buckwheat/
  * https://www.goodhousekeeping.com/food-recipes/healthy/g32186454/lentil-recipes/
  * https://www.thekitchn.com/25-easy-recipes-to-make-with-a-can-of-chickpeas-234833 
  * https://www.brit.co/duck-dinner-recipes/
  * https://www.livingchirpy.com/10-healthy-recipes-with-bacon/
  * https://quickasianrecipes.com/healthy-egg-recipes-for-weight-loss/
  * https://www.self.com/gallery/delicious-ways-to-eat-cottage-cheese 
  * https://www.tasteofhome.com/collection/50-healthy-salmon-recipes/
  * http://www.eatingwell.com/recipes/19239/ingredients/nuts-seeds/flax-seed/
  * https://www.bonappetit.com/gallery/chia-seed-recipes/
  * https://www.wellandgood.com/good-food/edamame-recipes/
  *  https://www.delish.com/cooking/g26001696/tofu-recipes/


