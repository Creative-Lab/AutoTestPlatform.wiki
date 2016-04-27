### INTRODUCTION:
To automate the test cases, we need to write the test cases in desired format, so that test engine can understand the each test steps and execute them accordingly.

### Sample test case:

Following is the example of ‘valid login’ functionality test case:

1.	Given user @A initialize; an application.
2.	And user verify if @O LoginLink; @A object is there; @C LogInLinkIsThere | LogInLinkIsNotThere;
3.	If @C LogInLinkIsThere; then @A click; on @O LoginLink;
4.	Otherwise first @A click; on @O SignUpLink; if @C LogInLinkIsNotThere;
5.	And then @A click; on @O LogIn_Link; in SignUp popup if @C LogInLinkIsNotThere;
6.	When user @A enter; email address in @O EmailText;
7.	And @A enter; password in @O PasswordTextBox;
8.	And finally @A click; on @O LogIn_Button;
9.	Then user sees if @O HiGreetingUserLink; @A object is there; to verify user is logged in successfully.

### Annotations used in test case:
1.	@A: Action  Action to be taken.
2.	@O: object  Object on which action to be taken.
3.	@D: Test data  Test data to be used.
4.	@S: Strategy  Test strategy to be used. For e.g. ‘ignorecase’ , ‘ignorespace’ etc.
5.	@I: Iteration  No. of iteration to run the test step.
6.	@R: Reusable  To call the already defined test cases. So that they can be reused.
7.	@C: Condition  Condition to decide that which test step to execute.