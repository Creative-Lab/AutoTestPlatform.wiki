1. One will need two files namely .key , .pem . One could create them or ask for them from the testlink            server admin. 

2. Add these two files two the bin folder of JDK(make sure it is the same JDK which is used by the system.This could be verified by command java -version).

3. Open a terminal/command prompt.
4. Set the directory of cmd/terminal to the installed and currently used bin folder of JDK.
5. Now execute the commands serially,
   1. keytool -genkey -alias server-alias -keyalg RSA -keypass changeit -storepass changeit -keystore     keystore.jks    (you will be prompted for several entries, fill it. At last you will be prompted for correct or incorrect option . Type yes and press enter)

   2. keytool -export -alias server-alias -storepass changeit -file server.cer -keystore keystore.jks

   3. keytool -import -v -trustcacerts -alias server-alias -file server.cer -keystore cacerts.jks -keypass changeit -storepass changeit  (you will be prompted for" Trust this certificate? [no]" . Type yes and press enter)
    
   After this you must see " Certificate was added to keystore[Storing cacerts.jks]".(one can also refer to the given link --->>http://docs.oracle.com/cd/E19798-01/821-1841/gjrgy/index.html)

6 . **Editing the hosts file** 
     
    1. _for windows_ ---->>>
    %systemroot%\system32\drivers\etc\ is the path where one could find the host file .
    Open this in any editor . And add the given line at the end of the file  ----->>> 
    **54.251.117.3    testlink.jabong.in**   
       
    2. _for mac_ ---->>>
    /private/etc/hosts  is the path where one could find the host file .
    Open this in any editor . And add the given line at the end of the file  ----->>> 
    **54.251.117.3    testlink.jabong.in**                
    
    There could be a possibility of missing admin rights . Make sure you override it. In case of mac one will need to make duplicate copy of host file and and replace it with the original one.