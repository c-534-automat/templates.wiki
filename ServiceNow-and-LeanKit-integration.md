# How to create an integration between ServiceNow and LeanKit? #

In this example I'll show you how to create a simple integration between ServiceNow and LeanKit using **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** platform.

Thanks to this integration you'll be able to synchronize your **ServiceNow** incidents to **LeanKit** cards in one step.

In order to create this integration on your **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** account you'll need to create one **Microservice**.

What you'll need to proceed:
* **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** account (you can <a href="https://app.c-534.io/profile/register" target="_blank">register</a> for a free trial)
* **<a href="http://www.zendesk.com" target="_blank">ServiceNow</a>** account (or you can use publicly available <a href="https://www.zendesk.com/register/#getstarted" target="_blank">demo account</a> for a free trial)
* **<a href="http://leankit.com" target="_blank">LeanKit</a>** account (you can <a href="http://info.leankit.com/get-leankit" target="_blank">register</a> for a free trial)

**Let's start!**  
## app.c-534.io setup
1. Import a ready Microservice from our github repository. Thanks to this Microservice c-534.io will be able to respond to event from ServiceNow and create new cards in LeanKit.   

## ServiceNow setup
1. Create a Business Rule in ServiceNow.
![](https://github.com/c-534/templates/blob/master/_img/servicenow_business_rule_edited.png)
![](https://github.com/c-534/templates/blob/master/_img/servicenow_business_rule_new_edited.png)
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