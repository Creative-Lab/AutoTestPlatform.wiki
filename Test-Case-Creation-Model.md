### Test Design Patter (BDD + POM)

Page object model (POM) is a design pattern that leads to inclusion of best practices and best solution for test structuring. Our Automation Framework facilitates us to design test structure in POM manner. All the functions can be performed in the specific page. In this way any change made in the UI will only affect that screens page functionality thus abstracting the changes from the test flow.  

**How to implement**  
Example: Jabong App Manual Login flow:-  

Step 1: User launches the app.  
Step 2: Open drawer page.   
Step 3: Click on login link on drawer page to open login page.  
Step 4: Enter email address in email text field.  
Step 5: Enter password in password text filed.  
Step 6: Press login button to login to user.  
Step 7: Open drawer page.  
Step 8: Verify logout link presence on drawer page to validate user logged in or not.  

**Page Functionality:-**  

|   Common Page      |       Home   Page      |    Drawer page                  | Login  Page      |
|--------------------|------------------------|---------------------------------|------------------|
| Launch application |    Open drawer page    | Open Login Page                 |Enter User Name   |
|                    |                        | Verify Logout Button Existence  |Enter Password    |
|                    |                        |                                 |Press Login Button|        

**Automation Test Flow:-**  

-	Common:Launch application  
-	Home:Open drawer page  
-	Drawer:Open Login Page  
-	Login:Enter User Name  
-	Login:Enter Password  
-	Login:Press Login Button  
-	Home:Open drawer page  
-	Drawer:Verify Logout Button Existence  


