### Background
There are certain inputs that test engine require to initiate.These set of inputs can be listed in properties file or can be passed through maven parameter.

* Through property file -- There is a property file named as 'uiautomation.properties' in 'resource' folder, which lists all inputs as key/value.
* Through Maven parameter -- Input can also be passed as maven parameter with '-D' followed by key=value. If particular key / value is not mentioned in maven parameter then those would be taken from property file itself.

### Different Inputs key:
* project.name -- Name of the project against which tests will be executed.

* application.url -- URL of an application under test.

* project.testmanagement -- Test management tool where test cases resides. Currently two are supported TestLink and Excel.

* project.testmanagement.url -- Optional. Would be required if test management tool is integrated with url like in test link we require this url.

* project.testmanagement.key -- Optional.Authorization key for test management. Like in test link there is a need to have such key.

* browserType -- If execution is on web, then browser can be mentioned as chrome or firefox or ie.

* execution.remote -- (TRUE/FALSE) It tells if execution has to be done on remote machine.

* execution.saucelab -- (TRUE/FALSE) It tells if execution has to be done on sauce cloud machine.

* execution.remote.url -- URL of remote if execution.remote or execution.saucelab is set to true.

* execution.debugmode -- (ON/OFF/OFF(STRICT)) It tells if execution has to be done on debug mode.

* execution.group -- Test group name to execute, all test cases under mentioned group will be executed.Engine will execute all test cases if not mantioned anything.

* execution.test.driver -- Test Driver to use like 'desktop' or 'andriod' or 'ios'.

* MaximumTimeout -- time out in seconds which is used by test engine to decide on time related activities.