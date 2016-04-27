###INTRODUCTION:
Test cases needs some test data. In our framework, we use different formats to define the test data.

###Annotation used for Test Data:
'@D' annotation is used to recognise that it the test data for particular test step.

###Different formats for test data:
We can define test data in mainly following 3 formats:

1. Plain text format: Plain text written, following the annotation '@D' is considered as test data. For e.g. 
"When user @A enter; email address @D myEmail@gmail.com; in @O emailTextbox;". in this test step 'myEmail@gmail.com' is the test data.

2. Test data derived from object's text using '{$}': In this format test data is not directly shown in plain text format. It is derived from object's text. for e.g. "User verify that @A us text present; at @O emailLabel; is same as @D {$emailTextbox};" in this test step test data is the text of object 'emailTextbox'.

3. Test data using test data table defined at test suite level: in this case. @D annotation is not used. All the test data is defined in a test data table which is present at test suite label. for e.g.

TestData

emailTextbox	                passwordTextbox

jabong.automation@gmail.com	Automation@123

First row of the table is the test objects and next row is the corresponding test data for those objects. Each column of a table represent the test data of a single object.
