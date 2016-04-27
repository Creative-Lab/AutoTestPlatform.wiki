###INTRODUCTION:
In some cases, user needs to execute a test step multiple times with different sets of test object/test data. In such cases user has to either write down the redundant test steps or he can use iteration.

###Annotation for Iteration:
'@I' is used to iterate the test steps.

###How To use Iteration:
User can provide iteration index range. for e.g. @I {1 to 6}, test step will be executed six times from index 1 to 6. instead of providing direct index value, user can use test object variable like '{$TestObject}'. here 'TestObject' refers to the name of text object.
