# How to create an integration between ServiceNow and LeanKit? #

In this example I'll show you how to create a simple integration between ServiceNow and LeanKit using **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** platform.

Thanks to this integration you'll be able to synchronize your **ServiceNow** incidents to **LeanKit** cards in one step.

In order to create this integration on your **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** account you'll need to create one **Microservice** in **<a href="http://app.c-534.io" target="_blank">c-534.io</a>**. If you want to know what a **Microservice** is please go ahead and read about it on our [wiki page](https://github.com/c-534/documentation/wiki/2.-Quick-Start#microservice)!

What you'll need to proceed:
* **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** account (you can <a href="https://app.c-534.io/profile/register" target="_blank">register</a> for a free trial)
* **<a href="http://www.zendesk.com" target="_blank">ServiceNow</a>** account (or you can use publicly available <a href="https://demo007.service-now.com/login.do" target="_blank">demo account</a>, User name: admin, Password: admin)
* **<a href="http://leankit.com" target="_blank">LeanKit</a>** account (you can <a href="http://info.leankit.com/get-leankit" target="_blank">register</a> for a free trial)

**Let's start!**  

## LeanKit setup
From LeanKit you will need to choose and get your desired board Id and lane Id where you want new cards to be created by the integration.   

1. To get your board id just open your LeanKit board in browser, you should see a similar url:  
```
https://{accountname}.leankit.com/kanban/api/boards/{boardId}
```  
So what you need is the {boardId} part. Copy this information e.g. into the text editor, you will need this later.

2. You will need also Lane Id and Card Type Id. To get those please use this url:
```
https://{accountname}.leankit.com/kanban/api/board/{boardId}/GetBoardIdentifiers
```
Fill in this url with your accountname and Board Id from the step above and paste into your browser address bar. After hitting enter you will see a JSON API response with all Card Types Ids and Lanes available on chosen board. Please choose one desired Card Type Id and one Lane Id and copy this for later use.

## c-534.io setup
1. Import a ready Microservice code from our github repository to your **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** account just by clicking this <a href="https://app.c-534.io/microservice/template-add/https://raw.githubusercontent.com/c-534/templates/master/servicenow/leankit/create_leankit_card_from_servicenow_notification.json" target="_blank">link</a>. This Microservice task will be to create new cards in LeanKit when new Incidents would be created in ServiceNow. Fill in with your LeanKit data like in the green box below:
![](https://github.com/c-534/templates/blob/master/_img/c534_new_microservice_edited.png)
1. Click "Save".
1. Now go to "Transformation" tab and fill in your card type ID from LeanKit. This is the card type which will be created in LeanKit by the integration.
![](https://github.com/c-534/templates/blob/master/_img/c534_microservice_transformation_edited.png)
1. After clicking the "Save" button the url in your browser will be updated with url of newly created Microservice. You will need the last part of this url, e.g. https://app.c534.io/microservice/YOU_WILL_NEED_THIS_PART. It's called "urlsafe".

## ServiceNow setup
1. Add a new Business Rule in ServiceNow. It's like defining an action in response to new Incident created in ServiceNow.
![](https://github.com/c-534/templates/blob/master/_img/servicenow_business_rule_edited.png)
1. Setup new Business Rule (fill in according to green boxes below):
![](https://github.com/c-534/templates/blob/master/_img/servicenow_business_rule_new_edited.png)
1. Setup "Advanced" properties of Business Rule by pasting this JavaScript code:
```javascript
function onAfter(current, previous) {
    try { 
        var r = new sn_ws.RESTMessageV2('LeanKit', 'post');
        var incident = {
            "number": String(current.number),
            "short_description": String(current.short_description)
        };
        var body = JSON.stringify(incident);
        r.setRequestBody(body);
        var response = r.execute();
        var responseBody = response.getBody();
        var httpStatus = response.getStatusCode();
    }
    catch(ex) {
        var message = ex.getMessage();
    }
}
```
![](https://github.com/c-534/templates/blob/master/_img/servicenow_business_rule_new_code_edited.png) 
<ol start=4>
<li>Click "Submit" to save newly created Business Rule.</li>
<li>Now add a new "REST message" definition. It will be used by Business Rule.</li>
</ol> 
![](https://github.com/c-534/templates/blob/master/_img/servicenow_rest_message_edited.png)  
1. Fill in the endpoint with c-534.io along with Microservice urlsafe you copied earlier in this tutorial. 
![](https://github.com/c-534/templates/blob/master/_img/servicenow_rest_message_new_edited.png)
The "Endpoint" you need to paste should be:
```
https://app.c-534.io/rest-json/URLSAFE_OF_YOUR_MICROSERVICE
```