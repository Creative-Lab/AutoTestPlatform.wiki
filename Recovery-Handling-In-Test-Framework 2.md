### INTRODUCTION : 
Recovery handling is the "logic execution" which recovers all the unexpected behaviour that happens during test execution.Recovery usually executes automatically without intervene the test execution flow.

### When It Get Executes : 
Recovery logic executes every time when test driver couldn't locate _test object_ on which action need to perform.

OR

It always executes for HIGH priority recovery test object. (Will be explained below).

### How to use it in Framework:
User need to tell the Test Framerwork, what to do during recovery execution.
So user prepare the property file (recovery file) which contains action to perform on particular recovery object during recovery execution.

Recovery files is made to update very rarely once it gains certain level of maturity.

Sample content of one of the recovery object for recovery file are as below:
* RecoveryObjectName1 = ButtonCloseOnPopup (Logical name of recovery test object)
* LocatingStrategy1 = ID (Locating strtaegy to locate the object)
* Location1 = jab-vchr-cls (Location Of test Object)
* RecoveryAction1 = click (Action to be taken once get the test object)
* RecoveryPriority1 = HIGH (Priority Of the test object).

There are five keys need to enter for recovery object to get register.Test Engine will look for these objects during exeution and perform action to recover if needed.

For example to make an entry for another recovery objects user will add another objects details like --
* RecoveryObjectName2 = "LOGICAL_NAME_OF_TESTOBJECT"
* LocatingStrategy2 = "LOCATING_STRATEGY"
* Location2 = "LOCATION OF OBJECT"
* RecoveryAction2 = "ACTION TO PERFORM"
* RecoveryPriority2 = "PRIORITY -- HIGH,N/A"

### Significance of key - "RecoveryPriority"
(refer When It Get Executes section before reding this).
RecoveryPriority key is made to handle the exceptional cases, in which test driver is ABLE to successfully locate the test object during test but COULDN'T perform action because it got hidden by recovery object.

So to recover from this type of situation we mark particular recovery object (which hides the test object) as HIGH, which tells the test engine to always check to see for HIGH priority recovery object and perform action if found, irrespective of the occurance of main test object.
However we rarely have to encounter such situations.

### Location Of Recovery files in Frameowrk:
Recovery property file with name - 'recovery.properties' is located for every project file in 'resource' folder of the framework.