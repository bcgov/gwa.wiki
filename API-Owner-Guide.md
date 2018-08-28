# How to manage your API endpoints


Table of Contents:

- [API Gateway Administrator application](#api-gateway-administrator-application)

- [Getting access to GWA](#getting-access-to-gwa)

- [Step 1: Log in with your IDIR account](#step-1-log-in-with-your-idir-account)

- [Step 2: Email confirmation to DataBC](#step-2-email-confirmation-to-databc)

- [Step 3: Access granted by DataBC](#step-3-access-granted-by-databc)

- [Managing your endpoints in GWA](#managing-your-endpoints-in-gwa)

- [Endpoint Page](#endpoint-page)

- [Endpoint Details Page](#endpoint-details-page)

- [Endpoint Groups Page](#endpoint-groups-page)

- [Log out](#log-out)


---

## API Gateway Administrator application

DataBC offers an API gateway for use with APIs owned and managed by the Province of BC. Staff with an IDIR account can now manage API endpoints through a web interface. Specifically the web application is called the [API Gateway Administration](https://gwa.apps.gov.bc.ca/int/) (GWA) app.

In order to use GWA you need to have an IDIR account and an API that uses the API Gateway.

If you wish to begin using the API Gateway, log into the [BC Data Catalogue](https://catalogue.data.gov.bc.ca) and click on the 'Register API button'. You will then be taken to an API registration form which is further described in the following [user guide](https://github.com/bcgov/argg-ui/wiki/API-Registration-Guide). Alternatively, please send an email to [data@gov.bc.ca](mailto:data@gov.bc.ca) and we can discuss your requirements.

If your API already uses the API Gateway and you wish to begin using GWA simply complete the steps below.

## Getting access to GWA

Navigate to [GWA](https://gwa.apps.gov.bc.ca/int/) at the URL below or through the [DataBC homepage](http://www2.gov.bc.ca/gov/content/data/about-data-management/databc/databc-products-services).

[https://gwa.apps.gov.bc.ca/int/](https://gwa.apps.gov.bc.ca/int/)


### Step 1 Log in with your IDIR account

Logging in will register your account with GWA but not grant access right away. During your first attempt to login you will be denied access. Step 2 will involve DataBC granting access.

![AO_Login](https://github.com/bcgov/gwa/blob/master/img/AO-Login.jpg)
Figure 1: IDIR Login


### Step 2 Email confirmation to DataBC

Send an email to [data@gov.bc.ca](mailto:data@gov.bc.ca) with the subject line &#39;API owner registration&#39;. Include the name of your API and a link to its associated [metadata record](https://catalogue.data.gov.bc.ca/dataset?) in the body of the email.


### Step 3 Access granted by DataBC

DataBC will send you an email when your IDIR account is granted access to the GWA along with control of your API endpoint(s).



## Managing your endpoints in GWA

### Endpoint Page

The first page you will see lists the endpoints which you have permissions to manage. If you do not see your API listed email [data@gov.bc.ca](mailto:data@gov.bc.ca) to confirm your access. You can return to this list at any time by clicking the &#39;Endpoints&#39; hyperlink found on the top left of the screen.

You will also see your IDIR user name listed in the top right corner of the screen. Just next to your user name is a log out button.


![AO_Endpoints](https://github.com/bcgov/gwa/blob/master/img/AO-Endpoints.jpg)
Figure 2: API endpoints list


### Endpoint Details Page

By clicking on the name of an endpoint in the &#39;Name&#39; column of the endpoints page you will be taken to the details page for that API.

Within the details page you can perform several actions including.

- Changing the name of your endpoint.

- Defining a rate limit for your API. This will define the maximum allowable requests that can be submitted to your API for a given time period. To define a rate limit click on the unit of time you wish to use and type in a number (integer) or use the up and down arrows to change the value. Available units of time include second, minute, hour, day, month and year.

You can also see the properties listed below. 

- The date, time and IDIR account for the creation of the endpoint.
- The host name for your API
- If the generation of &#39;Developer Keys&#39; is allowed.
- If groups are enabled. Groups provide you with the ability to grant individual account with access your API. If you wish to **enable automatic authorization** to your API for registered developers, simply disable groups.

If you wish to change the value of these properties email [data@gov.bc.ca](mailto:data@gov.bc.ca) and DataBC will make this change.


![AO-Endpoints-detail](https://github.com/bcgov/gwa/blob/master/img/AO-Endpoints-detail.jpg)
Figure 3: Endpoint details page


### Endpoint Groups Page

By clicking on the &#39;Groups&#39; link at the top of the page you will see a list of groups with access to your endpoint.

![AO_Groups](https://github.com/bcgov/gwa/blob/master/img/AO-Groups.jpg)
Figure 4: Groups page

By clicking on a group name you will be see the list of users in the group.

To add a user (i.e. &#39;github\_&lt;account name&gt;&#39;) to the group click on the &#39;Add username&#39; text in the top left corner, type the user name and then click the &#39;Add User&#39; button. Following this the user name should be listed in the &#39;User&#39; column.

To remove a user from the group, click the red trash can icon beside their name in the actions column.

**If you wish to automatically provide all API key holders with access to your API, do not create groups.**

![AO-Groups-Detail](https://github.com/bcgov/gwa/blob/master/img/AO-Groups-Detail.jpg)
Figure 5: Group administration


## Log out

To log out of GWA click on the log out button in the top right corner beside your IDIR user name