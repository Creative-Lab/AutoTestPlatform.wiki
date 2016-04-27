* Structure Grouping
 
<b>Grouping:- </b> 
Grouping is used to group a number of test cases into single unit, and all test cases within the same group can be run.At the same time multiple group can be run.Groups can be created in number of ways like in TestLink,Excel, etc.

<b>Groups in TestLink:-</b>
So In TestLink you can create group for different purpose like smoke,sanity and full suite etc.Basically groups are created in test link. We can attach desired test cases to the group and can run these test cases by group name. We have to add group name in property file of the project structure.If you want to run multiple group at a time then these should me written in property as well by comma separated.Below are some steps, how can we create a group in test link ?,how can we link test case within the group ?, how can we execute groups?,How to add and remove group from Test Case ?

<b> 1. How to create a group:-</b> 

    a) From test link home page>>click on [#Test Plan Management#] link >>Test group page appears

    b) Now click on [#create#] button to create a new Group>>create new Group page appears.

    c) Now Enter Group Name into [#Name#] text field>>Description of Group in [#Description#] test field.

    d) Check checkBox by name [#Active#]

    e) Check CheckBox by name [#Public#]

    @For More look into the Screen below.

![SampleObjectRepository](https://github.com/jabong/Jabong_GenericTestAutomationFramework/blob/master/img/CreateNewGroup.JPG?raw=true)
![SampleObjectRepository](https://github.com/jabong/Jabong_GenericTestAutomationFramework/blob/master/img/TestLinkHomePage.JPG?raw=true)

<b> 2. How link Test Case with Group:-</b>

    a) Go to you Project in test link>>Click on your test Plan in left side(Inside Test Specification link)

    b) Now Inside Test Plan your test cases would be visible and also can create new test case.

    c) Now Click on the test case, which you want to add to test group(newly created/existing).

    d) Now to the right side>>click on setting icon having alt tag-"Actions", This is shown below the heading [#Test Case#]

    e) Button panel is shown below >>Click on button [#Add to Test Plans#]

    f) Inside page appears having header Name-Add Test Case Version to Test Plans

    g) Here by select Group Name to which you want to add your current test case>>and click on add button.

    h) Test case successfully added to the Group(Test Plan). to check>>see Group Name below the same Test Case as shown in screen.

Note:- You can add a number of test case within the same group.

@For more look into the screen:


![SampleObjectRepository](https://github.com/jabong/Jabong_GenericTestAutomationFramework/blob/master/img/addTestcase_toGroup.JPG?raw=true)
![SampleObjectRepository](https://github.com/jabong/Jabong_GenericTestAutomationFramework/blob/master/img/addGroup.JPG?raw=true)
![SampleObjectRepository](https://github.com/jabong/Jabong_GenericTestAutomationFramework/blob/master/img/TestGroupInsideTestCase.JPG?raw=true)

<b> 3. how can we execute groups:- </b>
      Just mention your group name in configuration file need to prepare for execution. syntax could be follow as below:-
      <b>execution.group=[Group Name]</b>
      eg:- execution.group=Login

<b> 4. Add and Remove Groups from Test Cases:-</b>
    
    a) Go to Test Link homepage click on link [#Add / Remove Test Cases #]>>related page appear

    b) Now Select the group(Test Plan) from drop down you want to remove or add to the test case. This is shown with label [#Test Plan#]

    c) Now Click on the Test Plan>> on the right side panel related test cases shown in a grid with check box selection to    left and right side.

    d) In grid left side check boxes are used to add test case to test group selected in drop down (Test plan) 

    e) In grid right side check boxes are used to remove test cases from current group.

    d) after selection of particular check box click on to the button [#Add / Remove selected#].

@For more look into the screen below.

![SampleObjectRepository](https://github.com/jabong/Jabong_GenericTestAutomationFramework/blob/master/img/add_removeGroup.JPG?raw=true)
 
    

  
    