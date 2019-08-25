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





* **Configure Jenkins job** – Build jobs automatically whenever a Push event is performed of Github Repository


#### References:
* https://www.twilio.com/blog/2014/03/configure-windows-for-local-webhook-testing-using-ngrok.html
* https://dzone.com/articles/adding-a-github-webhook-in-your-jenkins-pipeline