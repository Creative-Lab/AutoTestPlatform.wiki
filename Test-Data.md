# **Introduction**
Test data play important role during the test automation. Test data is the data that is used during test execution for an application under test. Generic automation framework provide us different way to get and set the test data.

### **1. Define Suite level test data as data table**  
table column name should be same as object logical name

**Example 1:- User search with "Men" keyword**
    
 logical name of search box object is txtSearchBox

|   txtSearchBox     |
|--------------------|
|       Men          |      

TestStep: User @A enter; search data into @O txtSearchBox; // use Men as test data


**Example 2:- user search with multiple data keyword using Iteration keyword("I").**  
logical name of search box object is txtSearchBox

|   txtSearchBox     |
|--------------------|
|       Men          |
|      Women         |
|   Men Clothing     |      


**TestSteps: Single step with single test data**

User @A enter; search data into @O txtSearchBox; @I {1}; // use Men as test data  

User @A enter; search data into @O txtSearchBox; @I {2}; // use Women as test data  

User @A enter; search data into @O txtSearchBox; @I {3}; // use Men Clothing as test data   


**TestSteps: Single step with multiple test data using comma's separated**

User @A enter; search data into @O txtSearchBox; @I {1,2,3}; // step iterate for test data 1,2,3


**TestSteps: Single step with multiple test data using provided range**

User @A enter; search data into @O txtSearchBox; @I {1 to 3}; // step iterate for test data 1,2,3

### **2. Define Suite level test data as key value formate**

key name should be same as object logical name

**Example 1:- User search with "Men" keyword**
    
 logical name of search box object is txtSearchBox

**test data formate:-**
txtSearchBox = Men

TestStep: User @A enter; search data into @D {$txtSearchBox}; // use Men as test data


**Example 2:- user search with multiple data keyword using Iteration keyword("I").**  
logical name of search box object is txtSearchBox

**test data formate:-**
txtSearchBox = Men|Women|Men Clothing
   


**TestSteps: Single step with single test data**

User @A enter; search data into @D {$txtSearchBox[0]}; // use Men as test data  

User @A enter; search data into @D {$txtSearchBox[1]} // use Women as test data  

User @A enter; search data into @D {$txtSearchBox[2]} // use Men Clothing as test data   


### **3. Define Test Step level test data using @D annotation**

**Example 1:- User search with "Men" keyword**  
User @A enter; @D men; search data into @O txtSearchBox;

**Example 2:- User search with dynamic test data**
Like we have a variable "searchData" with value "Men"  

User @A enter; @D {$searchData}; into  @O txtSearchBox;


### **4. We have different way to set testData variables**

**Example 1:- set variable using setVariable action**

user @A setVariable; @D searchData#Men; // user set variable searchData with Men

**Example 2:- (Auto set feature) Set variable using enterdata;typetext;entertext;filltext;fillInWithText;type;enter; actions**

user @A enter; @D Men; into @O txtSearchBox; // After successfully send data into txtSearchBox, txtSearchBox as a variable set with "Men" data;

**Example 3:- (Auto set feature)Set variable using getobjectproperty;fetchobjectproperty;getobjectattribute;fetchobjectattribute; actions**

user @A getobjectproperty; @D text; from @O txtSearchBox; // user set variable txtSearchBox with text of txtSearchBox object.

