This Automation framework supports the following step annotations:

* **@A**
* **@O**
* **@R**
* **@D**
* **@I**
* **@S**
* **@C**

**Step annotation syntax:-** [Annotation][SPACE][AnnotationRelatedData][';']

**@A annotation**:-

|     Annotation     |       Name             |               Description                     |
|--------------------|------------------------|-----------------------------------------------|
|       @A           |    Action              |  Action on Elements like click,sendKey etc.   |  

    Example:-
    * @A click; on @O loginButton;

**@O annotation**:-

|     Annotation     |       Name             |     Description          |
|--------------------|------------------------|--------------------------|
|       @O           |    Object              |   Element logical name on which we are going to perform action|

    Example:-
    * @A click; on @O loginButton;


**@R annotation**:-

|     Annotation     |       Name             |     Description           |
|--------------------|------------------------|---------------------------|
|       @R           |    Reusable            | Use to reuse the Test Case and page functionality|

    Example:-
    * @R LoginPage:User Submit Credentials;

    LoginPage is testSuite and
    User Submit Credentials is the functionality of LoginPage module
  

**@D annotation**:-

|     Annotation     |       Name   |     Description           |
|--------------------|--------------|---------------------------|
|       @D           |    Data      | Data you want to use for test step|

    Example:-
    * @A senkey; @D jabong.automation@gmail.com; @O usrIDTxtBox;


**@I annotation**:-

|     Annotation     |       Name   |     Description           |
|--------------------|--------------|---------------------------|
|       @I           |    Iteration | Use to iterate the steps,testcase,module functionality multiple times |

    Example:-
    * @R ShoppingBag:Delete Item From Shopping bag; @I {1 to {$productsCount}};
    This step iterate for productsCount times, to remove the product from shopping bag 
    * @R ShoppingBag:Delete Item From Shopping bag; @I {1 to 10};
    This step iterate for 10 times, to remove the product from shopping bag 
    * @R ShoppingBag:Delete Item From Shopping bag; @I {1};
    This step remove only one product from shooping bag

**@S annotation**:-

|     Annotation     |       Name   |     Description           |
|--------------------|--------------|---------------------------|
|       @S           |    Strategy  | Use to execute the teststeps with some specific way |

    Example:-
    * @A verifyTestElementProperty; @D text; @O HomePageTitle; @S partialmatch,ignorecase;

**Strategy  :-** ignorespace,skip,ignorecase,partialmatch,exactmatch,optional,critical,nowait
* ignorespace :- Use to ignore the space while compare two element properties.
* skip        :- use to skip the testStep;
* ignorecase  :- Use to ignore the Uper and lower case while compare two element properties.
* partialmatch:- Use to partial match two element property.
* exactmatch  :-  Use to exact matching of two element property.
* optional    :- Use to make an step as optional;
* critical    :- Use to make test step as critical;
* nowait      :- Use when you want no wait for any element;


**@C annotation**:-

|     Annotation     |       Name   |     Description           |
|--------------------|--------------|---------------------------|
|       @C           |  Conditional| Use to execute step on the basis of some condition ||

    Exmaple:-
    * @A isobjectpresent; @O HomePageBanner; @C Is_HomePageBanner_Present|Is_HomePageBanner_NotPresent;  
    * User @A click; on @O HomePageBanner; @C Is_HomePageBanner_Present;
    * User @A click; on @O DrawerButton; @C Is_HomePageBanner_NotPresent;

    In the above example If HomePageBanner is present then user click on HomePageBanner else user click on DrawerButton;