  
**How To Write Test Cases**
  
Generic automation framework can support any type of Test management tool,Currently it support Excel and TestLink for Test Case management.  
  
**High-level guidelines for writing test cases**
* Keeping test suites and test cases as easy to understand as possible for people familiar with the domain
* Suite should be represent the module of your application
* All the module relates Test Case(Functionality) should be contains in one suite

**Low-level guidelines for writing test cases**
* Use predefined annotation to create test steps
* Test Steps should be more descriptive
* Each annotation functionality should be ended by semi-colon(";")  

**Lets take a Jabong app login scenario** 

    Create Automation testcase For given login Manual Steps:-  

    Step 1: User launches the app.  
    Step 2: Open drawer page.   
    Step 3: Click on login link on drawer page to open login page.  
    Step 4: Enter email address in email text field.  
    Step 5: Enter password in password text filed.  
    Step 6: Press login button to login to user.  
    Step 7: Open drawer page.  
    Step 8: Verify logout link presence on drawer page to validate user logged in or not.  
  

***

**Lets take TestSuite name:** LOGIN

**Page require for login functionality:-** HomePage, DrawerPage, LoginPage  

  **HomePage:** OPEN_DRAWER_PAGE 
       
| |   OPEN_DRAWER_PAGE                                                            |
|--------------------|-------------------------------------------------------------------------------|
| HomePage           |   And @A click; on @O btnDrawer; to open the drawer page;                     |
| |   And @A  isobjectpresent; on @O txtUserName; to load drawer page @S critical;|                    
| |  And @A isobjectpresent; on @O textDrawerList; to load drawer page item;      |            


**DrawerPage:** OPEN_LOGIN_FORM,VERIFY_USER_LOGIN_SUCCESSFULLY

|                    |   OPEN_LOGIN_FORM                                                                      |   VERIFY_USER_LOGIN_SUCCESSFULLY|                                            
|--------------------|----------------------------------------------------------------------------------------|-----------------------------------------|
| DrawerPage         |   To visible element user @A swipeToElementVisible; @D up; to @O linkLoginOnDrawerPage;|And @A waitforobjecttodissapeare; on @O txtUserName; to load home page|
|                    |   And @A  isobjectpresent; on @O txtUserName; to load drawer page @S critical;         |@R HomePage: OPEN_DRAWER_PAGE;|                    
|                    |   And @A isobjectpresent; on @O textDrawerList; to load drawer page item;              |And @A  isobjectpresent; on @O txtUserName; to load drawer page|    
|                    |                                                                                        |Then user get successfully logged when @A  isobjectpresent; on @O imgProfileDropDown; @S critical; |

**LoginPage:** ENTER_LOGIN_USER_DETAILS

|                    |   ENTER_LOGIN_USER_DETAILS                                                    |
|--------------------|-------------------------------------------------------------------------------|
| LoginPage          |   And @A enter; the Email-id in @O txtUsernameOnLoginPopup;                   |
|                    |   And @A enter; the Password in @O txtPasswordOnLoginPopup;                   |                    
|                    |  And @A submit; the credentials on @O btnSignInOnLoginPopup;                  |

  



**TestCase:** VALIDATE_LOGIN_FUNCTIONALITY

| VALIDATE_LOGIN_FUNCTIONALITY|
|-----------------------------|
|@R HomePage:OPEN_DRAWER_PAGE;|                             |
|Open login page from drawer by invoke @R DrawerPage:OPEN_LOGIN_FORM;|                             
|@R LoginPage:ENTER_LOGIN_USER_DETAILS;|
|@R REUSABLE_FOR_DRAWER_PAGE:VERIFY_USER_LOGIN_SUCCESSFULLY;|

