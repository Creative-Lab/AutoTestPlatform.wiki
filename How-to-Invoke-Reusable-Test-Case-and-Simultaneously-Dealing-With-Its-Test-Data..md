###INTRODUCTION:
In Generic automation framework, user can reuse the already written test cases, while authoring the new test case.
In most of the test cases user have to login on application. In that cases user don't need to write down the repeating test steps to login. User can recall the already written login test case.

###How to Invoke Reusable Test Case:
'@R' annotation is used to invoke the reusable test cases. Its format is:

@R Test Suite name: Test case name

For e.g. if user has to invoke login test case then he can use:

@R Login_Test_Suite : Login_On_Application.

Once test engine come across @R annotation, engine executes the invoked test case step by step, then execution flows return to the next step of the main test case.

###Dealing With Reusable test case's Test Data:
'@I' annotation is used for this purpose. It tells the test engine that which row of test data table will be used while executing test data.