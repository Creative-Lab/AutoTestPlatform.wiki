##**Introduction**  

One of the biggest complaints against automated testing framework is the consequences of an unhandled unexpected application behaviour. During the automated test’s execution, unexpected situations can occur, like popup,or application window may overlap with the point where a mouse click or any action should be simulated.
Generic automation framework provoids different machenism to handle such unexpected application behaviour.

    "recovery.properties" is the master key of recovery handling where we define object and action in some specific format. 
 
**There are two different level of recovery handling**:-  

 * **High priority recovery Object**  :- Recovery engine will always recover test objects before simulating test step.
 * **Low priority recovery Object**   :- Recovery engine will recover unexpected test objects only if requested test object is not present.
    
    TestSteps will execute after recovery handling.
 
**Format of recovery.properties to define the recovery object**
 
     require five attributes to defines recovery object:-  

     RecoveryObjectName: - It define the object logical name 
     LocatingStrategy  : - It define strategy to find the locator
     Location          : - It define actual location of the locator
     RecoveryAction    : - It define action which perform on object
     RecoveryPriority  : - It define priority of the recovery object
  

    All the attribute should be follow by recovery object sequence number
  
**Example of "recovery.properties":-**
        
        #Recovery Object 1 -- 
	RecoveryObjectName1=ButtonCloseHelpToolTip
	LocatingStrategy1=ID
	Location1=com.jabong.android:id/img_cross
	RecoveryAction1=click
	RecoveryPriority1=HIGH
	
	#Recovery Object 2 -- 
	RecoveryObjectName2=ButtonCloseHelpToolTip
	LocatingStrategy2=ID
	Location2=com.jabong.android:id/img_cross
	RecoveryAction2=click
	RecoveryPriority2=Low
	
	#Recovery Object 3 -- 
	RecoveryObjectName3=Password
	LocatingStrategy3=ID
	Location3=com.jabong.android:id/help_acs_pass_image
	RecoveryAction3=click
	RecoveryPriority3=High

 
 
 
**"recovery.properties" should be present inside "project_name/RecoveryFiles" folder name.**