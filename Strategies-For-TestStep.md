### INTRODUCTION:
Strategies for test step tells the test engine how particular teststep, is being treated during its execution.

### How It Being Used:
Strategy is defined with annotation @S or @s for test step.

### Different strategies For test step:
* IGNORESPACE -- Engine will ignore all spaces while verifying text.
* IGNORECASE -- Engine will ignore case of the text to verify.
* SKIP -- Engine will skip the test step and continue furthur.
* OPTIONAL -- Engine will not FAIL test step marked as 'optional'.
* CRITICAL -- Engine will halt test case execution with FAIL status, if test step marked as 'critical' fails.
* EXACTMATCH -- Engine will exactly match the text to verify.
* PARTIALMATCH(default) -- Engine will match the text to verify partially.

Note -- We can use these strategies togeather in test step as well, like -- @S ignorespace,ignorecase;
