### Jenkins-GitHub Integration
![WebHook](https://github.com/rajendrapenumalli/Devops_Jenkins_Notes/blob/master/WebHook.png)


### Components Involved
  * Jenkins
  * Ngrok
  * Github Webhooks

### About Ngrock
* Public URLs for exposing local web server.`
* (Assume If) ngRock Proxy for Jenkins running (on localIP and port 8080),URL :
 https://228b9f82.ngrok.io/github-webhook/
* Ngrok is a reverse proxy that allows traffic to be redirected from the generated url to wherever your local server is running.

### Steps on Github 
* **Configure a Github Webhook** – Github Webhook will send notifications(Triggers) to Jenkins Server about any push activity happening on Repository;
    * Go to your project repository.
    * Go to "settings" in the right corner.
    * Click on "webhooks."
    * Click "Add webhooks."
    * Write the Payload URL as 'https://228b9f82.ngrok.io/github-webhook/'

### Steps on Jenkins 
* **Configure Jenkins Settings** – Build jobs automatically whenever a Push event is performed of Github Repository
    * Navigate to Manage Jenkins -> Configure System
    * Scroll down and you will find the GitHub Pull Requests checkbox. 
    * In the Published Jenkins URL, add the repository link: 
      https://github.com/rajendrapenumalli/SampleSonarQubeProject
    * Click on "Save."

* **Configure Jenkins pipeline job** :
   * Go to the Jenkins pipeline and select "GitHub hook trigger for GITScm polling."
   *  With this webhook to jenkinsfile job and for every a developer commit to GitHub, new build will be triggered.

#### References:
* https://www.twilio.com/blog/2014/03/configure-windows-for-local-webhook-testing-using-ngrok.html
* https://dzone.com/articles/adding-a-github-webhook-in-your-jenkins-pipeline
* https://www.bogotobogo.com/DevOps/Jenkins/Jenkins_on_EC2_4_GitHubHook_Notification_to_Jenkins_Server.php