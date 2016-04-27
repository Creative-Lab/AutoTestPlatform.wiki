## Require parameter for execution

We have to set automation properties for all platforms -

### Desktop

* project.name=Jabong_NewSiteDesktopAutomatedSuite (name of the project)
* execution.group=smoke (name of test execution group, use comma separated for multiple groups)
* MaximumTimeout=20 (defined maximum timeout)

Test Management Related Details
* project.testmanagement=testlink (name of test management)
* project.testmanagement.url=https://testlink.jabong.in/lib/api/xmlrpc/v1/xmlrpc.php (url of test management)
* project.testmanagement.key=0e6802b4f81d3643d1f3666623b9ca22 (key of test management)

Test Driver Related Details
* execution.test.driver=desktopDriver (driver for desktop)
* application.url=http://www.jabong.com/ (application url for testing)
* drivercapability.browserName=chrome, firefox, IE (browser name on which we will perform execution)
* execution.remote=true (when we do execution on different machine)/false (when we do execution on same machine)
* execution.remote.url=http://172.18.41.88:4444 (specify the remote url with port number on which we want to run the execution and execution.remote=true)
* execution.debugmode=ON(every action will take screenshot and screenshot will not come in error step)/OFF (every action will not take screenshot and screenshot will come in error step)
* browser.cookie=SITEID=new_site_10=.jabong.com (browser cookie for application url)


### Android

* project.name=Jabong_NewSiteDesktopAutomatedSuite (name of the project)
* execution.group=smoke (name of test execution group, use comma separated for multiple groups)
* MaximumTimeout=20 (defined maximum timeout)

Test Management Related Details
* project.testmanagement=testlink (name of test management)
* project.testmanagement.url=https://testlink.jabong.in/lib/api/xmlrpc/v1/xmlrpc.php (url of test management)
* project.testmanagement.key=0e6802b4f81d3643d1f3666623b9ca22 (key of test management)

Test Driver Related Details
* execution.test.driver=mobileDriver (driver for mobile)
* drivercapability.platformVersion=4.4 (platform version of device)
* drivercapability.platformName=Android (name of platform of device)
* drivercapability.deviceName=Android (name of device)
* drivercapability.udid=05eb3efc53cced89 (unique id of the device from adb devices)
* drivercapability.app=jabong-2.2.0.3-Staging-1.8.apk (apk file of app)
* drivercapability.newCommandTimeout=180 (timeout for currently running command when multiple are in progress and next is in queue)
* execution.test.driver=andriodtestdriver (for android)
* application.url=null (application url of testing)
* drivercapability.browserName=chrome, firefox, IE (required browser name)
* execution.remote=true (when we do execution on different machine)/false (when we do execution on same machine)
* execution.remote.url=http://172.18.41.88:4444 (specify the remote url with port number on which we want to run the execution)
* execution.debugmode=ON(every action will take screenshot and screenshot will not come in error step)/OFF (every action will not take screenshot and screenshot will come in error step)


### IOS

* project.name=Jabong_NewSiteDesktopAutomatedSuite (name of the project)
* execution.group=smoke (name of test execution group, use comma separated for multiple groups)
* MaximumTimeout=20 (defined maximum timeout)

Test Management Related Details
* project.testmanagement=testlink (name of test management)
* project.testmanagement.url=https://testlink.jabong.in/lib/api/xmlrpc/v1/xmlrpc.php (url of test management)
* project.testmanagement.key=0e6802b4f81d3643d1f3666623b9ca22 (key of test management)

Test Driver Related Details
* execution.test.driver=mobileDriver (mobile)
* drivercapability.platformVersion=4.4 (platform version of device)
* drivercapability.platformName=IOS (name of platform of device)
* drivercapability.deviceName=IOS (name of device)
* drivercapability.udid=05eb3efc53cced89 (unique id of the device from adb devices)
* drivercapability.app=jabong-2.2.0.3-Staging-1.8.apk (apk file of app)
* drivercapability.appActivity=com.jabong.android.view.activity.SplashActivity (app launch activity for android oonly)
* drivercapability.appPackage=com.jabong.android (unique package for IOS app)
* drivercapability.newCommandTimeout=180 (timeout for currently running command when multiple are in progress and next is in queue)
* execution.test.driver=iostestdriver (for ios)
* application.url=null (application url of testing)
* drivercapability.browserName=chrome, firefox, IE (required browser name)
* execution.remote=true (when we do execution on different machine)/false (when we do execution on same machine)
* execution.remote.url=http://172.18.41.88:4444 (specify the remote url with port number on which we want to run the execution)
* execution.debugmode=ON(every action will take screenshot and screenshot will not come in error step)/OFF (every action will not take screenshot and screenshot will come in error step)