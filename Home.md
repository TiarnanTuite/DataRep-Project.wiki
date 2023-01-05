Welcome to the DataRep-Project wiki!

My Project is a Macronutrient calculator developed using the MERN stack, that allows you to get your calories and macronutrients by entering your details.

 My project has a Navigation bar that links to all components of my project using client side-routing and will change into a button option if the page becomes too small to view in the Navigation Bar(e.g opening console). 

 Using Express and Mongoose I have functional sign up and log in components that work by updating the entered information to a MongoDB database, then reading from the database to compare and validate the log in. I have imported 'bcrypt' to encrypt the password sent to the database and also decrypt it when read back to compare.

 My calorie calculator is created using maths from google calorie calculator formulas and my macronutrient calculator is created through my own knowledge from researching how to divide your Macros.

 When signing in you must enter a valid email and you will be alerted if you sign in correctly or if the account has been signed up before. When logging in the email is case sensitive and if any of the details are wrong, you will be alerted that there is no user with the details entered. If the details are correct you will be alerted and redirected to the home page.