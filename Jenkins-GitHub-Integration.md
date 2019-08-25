### Jenkins-GitHub Integration
![WebHook](https://github.com/rajendrapenumalli/Devops_Jenkins_Notes/blob/master/WebHook.png)


### Components Involved
  * Jenkins
  * Ngrok
  * Github Webhooks

### About Ngrock
* Public URLs for exposing local web server.
* Ngrok is a reverse proxy that allows traffic to be redirected from the generated url to wherever your local server is running.



### Steps
* **Configure a Github Webhook** – Github Webhook will send notifications(Triggers) to Jenkins Server about any push activity happening on Repository
* **Configure Jenkins job** – Build jobs automatically whenever a Push event is performed of Github Repository


#### References:
* https://www.twilio.com/blog/2014/03/configure-windows-for-local-webhook-testing-using-ngrok.html