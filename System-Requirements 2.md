What we need for our execution can be divided into two parts.

1. Execution Machine Requirement.
2. Executor Machine Requirements.

_**Execution Machine Requirement.**_

Here what we mean by the execution machine is, the machine on which the execution is going to be triggered. So in order to proceed with a proper execution we need some dependencies to be present at the execution machine.

* > **Appium Server** :

  It is required only when we are dealing with mobile apps or mobile web. This server can be downloaded from [here](https://bitbucket.org/appium/appium.app/downloads/). Once downloading the server, we will have to install it on the corresponding machine and then run it.

* > **Selenium Server + ChromeDriver:** 

  They are combinedly required when we are dealing with desktop web application. The selenium server can be downloaded from [here](http://www.seleniumhq.org/download/) and the chromedriver could be downloaded from [here](https://sites.google.com/a/chromium.org/chromedriver/downloads) . Once we get the selenium standalone jar as well as chromedriver we need to start the Selenium Server . So we need to put them both them both in a same folder and in cmd or terminal cd to the same folder and execute the below mentioned command.
                    java -Dwebdriver.chrome.driver=chromedriver.exe -jar selenium-server-standalone-XXXXXXX.jar

* > **Xcode and libimobile devices(only for iOS app automation)**: 

   These dependencies are combinedly used for iOS App automation. The xcode could be downloaded from app store while the libImobileDevices could installed via terminal through the given command. _install libimobiledevice_ .

* > **Android SDK(only for android app and web automation)** : 
   
   This dependency is only needed when we are running our automation suite on android applications. The Android SDK could be downloaded from [here] 
(http://developer.android.com/sdk/index.html#top). In order to make the SDK work for you , one will have to perform some steps which could be found at [android SDK tutorial]
(http://www.androidcentral.com/installing-android-sdk-windows-mac-and-linux-tutorial).

* > **JDK 1.6 - 1.8 or above** : 
    
   The framework basically uses JDK 1.6 to 1.8 or above. The JDK should be installed at the machine and its proper path should be set in the machine.The complete reference to download and install the JAVA could be referenced from [here]
(https://www.java.com/en/download/help/download_options.xml)


_**Executor Machine Requirement.**_

Here what we mean by the Executor machine is, the machine through which the execution is going to be triggered. So in order to proceed with a proper execution we need some dependencies to be present at the Executor machine.

* > **JDK 1.6 - 1.8 or above** : 
    
   The framework basically uses JDK 1.6 to 1.8 or above. The JDK should be installed at the machine and its proper path should be set in the machine.The complete reference to download and install the JAVA could be referenced from [here]
(https://www.java.com/en/download/help/download_options.xml)

* > **IDE for debugging (Eclipse)** :

  Currently we are using Eclipse as an IDE. So in order to debug the framework we need to install the Eclipse IDE on the corresponding machine. One can download the Eclipse from [here]
(https://eclipse.org/downloads/) . 
 
* > **Maven** :
 
 Maven is being used as project management tool in the framework . So in order to execute the framework we need to download maven and set its path in our system. Maven could be downloaded from [here]
(https://maven.apache.org/download.cgi) . In order to set its path into one system one can follow the [given steps]
(http://www.tutorialspoint.com/maven/maven_environment_setup.htm) . 
Maven could also be plugged into the eclipse the step by step procedure is as [follows]
(http://stackoverflow.com/questions/8620127/maven-in-eclipse-step-by-step-installation). 

* > **Test Management System(TestLink)** : 

 TestLink is a web-based test management system that facilitates software quality assurance. In order to access testlink we will have to perform some steps which are listed [here]
(https://github.com/jabong/Jabong_GenericTestAutomationFramework/wiki/Enable-TESTLINK-on-local-machine)