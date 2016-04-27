# Introduction

Different strategies can be applied to 'test step' while writing test cases, which can change the impact of test step execution, 'strategies' can be specified under annotation @S in the test step.
To understand the concept we need to know what all strategies we have to apply. So following are the details of strategies which can be applied to any test step.

## List of strategies:

### Optional : 
Optional will make particular test step as PASS irrespective of its execution status. This strategy can be used for the test object which appears randomly during test execution, like some advertisement popup or anything which is not the part of functional flow. _SYNTAX : @S optional;_ :+1: Example :  _@A click; @O anyObject; @S optional;_

### Partial Match :
(Enable by default) Partial match is used to compare two text as substring in java. _SYNTAX : @S partialmatch;_ .__
:+1: Example : _@A verify object property; @O anyObject; @D text # abc; @S partialmatch_ . So here, 'abc' is checked to be contained in text property of object.

### IgnoreCase :
Ignore case will ignore the case when expected and actual text is matched. _SYNTAX : @S ignorecase;_ .
:+1: Example : _@A verify object property; @O anyObject; @D text#abc; @S ignorecase;_

### ExactMatch :
Exact match is opposite of partial match. This will exactly match the expected and actual text. _SYNTAX : @S exactmatch;_  .:+1: Example : _@A verify object property; @O anyObject; @D text#TextTobeMatched; @S exactmatch_

### IgnoreSpace :
Ignore space will ignore the spaces while matching expected and actual text. _SYNTAX : @S ignorespace;_ :+1: Example : _@A verify object property; @O anyObject; @D text#TextTobeMatched; @S ignorespace;_

### Critical :
If test step marked as 'Critical' fails then test case execution break with FAIL status . _SYNTAX : @S critical;_ . 
:+1: Example : _@A is object present; @O anyObject; @S critical;_

### Nowait :
By default, for every test step, test engine wait for particular object to appear. If user want to not to wait then this strategy can be used.This is mainly used to enhance the time performance of test cases.  _SYNTAX : @S nowait;_ .
:+1: Example : _@A is object present; @O anyObject; @S nowait;_

### Skip :
'Skip' strategy will skip the particular test step execution._SYNTAX : @S ignorespace;_  .
:+1: Example : _@A AnyAction; @O anyObject; @D Any Data; @S skip;_

 