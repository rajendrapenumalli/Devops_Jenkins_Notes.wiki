### Jenkins Setup
##### Docker Way
* Pull and Run Jenkins Docker Image
* Command :   _**docker run -d -p 49001:8080 -v $PWD/jenkins:/var/jenkins_home:z -t jenkins/jenkins**_

##### Run  Command to see Jenkins startup logs: 
* $ docker **logs container id**
    - logs will show password to unlock Jenkins

##### Sample Snippet of Jenkins Startup Logs
```
-----------------
-----------------
Please use the following password to proceed to installation:
cc2565689c0f464d8c0fb09cf6926301
This may also be found at: /var/jenkins_home/secrets/initialAdminPassword
```


#### References:
* https://support.cloudbees.com/hc/en-us/articles/209715698-How-to-add-Java-arguments-to-Jenkins-
* https://wiki.jenkins.io/display/JENKINS/Starting+and+Accessing+Jenkins
* https://support.cloudbees.com/hc/en-us/articles/204626754-Add-Command-Line-Jenkins-Parameter-arguments-to-Tomcat
* https://wiki.jenkins.io/display/JENKINS/Administering+Jenkins
* https://www.blazemeter.com/blog/how-to-install-jenkins-on-the-apache-tomcat-server/
* https://support.cloudbees.com/hc/en-us/articles/204947684-How-can-I-Run-A-Sonar-Analysis-Without-Maven-
