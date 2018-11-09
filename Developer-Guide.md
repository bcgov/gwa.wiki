# API Management Service Overview
![](https://raw.githubusercontent.com/bcgov/gwa/master/img/overview.png)
Figure 1: Overview

# Requesting and Managing API keys


Background Information:

- [Developer API key application](#developer-api-key-application)

- [Developer API keys](#developer-api-keys)

- [BC Government on GitHub](#bc-government-on-github)

- [BC Data Catalogue](#bc-data-catalogue)


[Instructions:](#instructions)

- [Step 1: Get a GitHub account](#step-1-get-a-github-account)

- [Step 2: Register with the API Gateway](#step-2-register-with-the-api-gateway)

- [Step 3: Authorize your GitHub account](#step-3-authorize-your-github-account)

- [Step 4: Explore the API key app](#step-4-explore-the-api-key-app)

- [Step 5: Enable API keys](#step-5-enable-api-keys)

[Requesting a developer API key](#requesting-a-developer-api-key)

- [Step 1: Discover](#step-1-discover)

- [Step 2: Learn and Experiment](#step-2-learn-and-experiment)

- [Step 3: Request API access](#step-3-request-api-access)

- [Step 4: Receive an API key](#step-4-receive-an-api-key)

---

## Developer API key application


DataBC offers an API gateway for use with APIs owned and managed by the Province of
BC.  Various services are available for
different users. For example, users include DataBC system administrators, BC
Government API owners, and developers. 

Developers with a GitHub account can manage, request and replace API keys through a web
interface. Specifically the web application is called the Developer API key
app.

If you wish to begin using this application, follow the instructions below.

### Developer API keys


For APIs that require a key, and where approved by API owners, the Province of B.C.
enables access to developer API keys. Keys are unique to each individual
developer and provide the ability to make up to 2 requests per second. API keys are non-transferable and can be replaced if you notice unauthorized use. If you experience any issues with your API key please contact [data@gov.bc.ca](mailto:data@gov.bc.ca).

Developer API keys are designed to support exploration and the development of scripts and
applications. If you are building an application for the Province of B.C. you
can use your developer API key for testing and development. Once the application
code is delivered to the Province of B.C. the respective Ministry will begin to
make use of their own **_production_** API key granted to the API(s).
 

### BC Government on GitHub


The Province of BC is using GitHub ([github.com/bcgov](https://github.com/bcgov)) to store API specifications and
supporting documentation. Although we provide the main details on all APIs in
the [BC Data Catalogue](https://catalogue.data.gov.bc.ca/) we also use GitHub for more technical
information and hosting code. Specific to code we also use GitHub when
releasing code under an open license.


The Province of BC is also using GitHub for issue tracking and [project boards](https://help.github.com/articles/creating-a-project-board/). 

 

### BC Data Catalogue

[BCDC](https://catalogue.data.gov.bc.ca/) is an online application that helps users to find, understand and
explore APIs, Data and Applications. The catalogue also provides contact
information so that data users can contact Data Custodians for additional
information if required.   

Data, APIs and Applications registered and presented through the BC Data
Catalogue are managed by Data Custodians from across the broader
public service. The Data Custodial Organizations are visible under the
Organizations tab.

DataBC manages the BC Data Catalogue software and infrastructure, and delivers
user training and authorization management.

## Instructions


### Step 1 Get a GitHub account

To request developer API keys you require a GitHub account. To create a free GitHub account, follow the instructions at [github.com/join](https://github.com/join).


### Step 2 Register with the API Gateway

To register with the API Gateway you simply need to join the
[bcgov-keygen](https://github.com/bcgov-keygen) GitHub organization. You can do this by clicking the 'Get API Key' button in an API console within [BCDC](https://catalogue.data.gov.bc.ca/), and then providing your GitHub ID. Alternatively, you can join by visiting the [Developer API Key app](https://gwa.apps.gov.bc.ca/) and clicking the 'Request Access' button.

![](https://raw.githubusercontent.com/bcgov/gwa/master/img/API_Keys.JPG)
Figure 2: Application interface


### Step 3 Authorize your GitHub account

You will receive an email immediately requesting you to confirm the authorization.


### Step 4 Explore the API key app

Once you have authorized GWA, you will see the API keys page. You will
also see your GitHub ID on the top right of the screen next to the log out
button.


### Step 5 Enable API keys

Review the [Terms of Use](http://www2.gov.bc.ca/gov/content/data/open-data/api-terms-of-use-for-ogl-information) and check to box to activate the ability to generate developer API keys.

After clicking on ‘Create API Key’ you will see your API key(s) at the top
of the screen which has access granted to the APIs listed under 'Applications'.

![](https://raw.githubusercontent.com/bcgov/gwa/master/img/Enable_API_Keys.JPG)
Figure 3: Developer API key app

If you need to replace your API key with a new one, you can click on ‘Replace API Key’.

## Requesting a developer API key

### Step 1: Discover

Navigate to the [BC Data Catalogue](https://catalogue.data.gov.bc.ca/dataset?) at the URL below or through the [DataBC homepage](https://data.gov.bc.ca/) and discover an API. You can search for an
API using a keyword search or by filtering on the ‘Web Service / API’ dataset type. You may also search by using the ['OpenAPI spec'](https://catalogue.data.gov.bc.ca/dataset?tags=OpenAPI+spec) tag to find metadata records containing API consoles.

Once you find an API, click on the title to open the metadata record.

[https://catalogue.data.gov.bc.ca/](https://catalogue.data.gov.bc.ca/)


### Step 2: Learn and Experiment

Within the ‘Data and Resources’ section of the API metadata record click on ‘API Console’.
The API console will allow you to test the API, explore its resources and
parameters. You can also use the 'Server' drop-down list to select an environment to test against including delivery, test and production (figure 5). 

![](https://raw.githubusercontent.com/bcgov/gwa/master/img/DEV_Resources.jpg)
Figure 4: Data and Resources list

Not all APIs require keys, however, those that do will require you to provide one. You can provide a key automatically by clicking 'Get API Key' and entering your GitHub credentials. You can also manually enter a key by clicking 'Enter API Key'.

If you wish to create or delete API keys or review a list of APIs that are available to you click on 'Manage API Keys'.

The 'API Key Help' button will take you to this Developer Guide page.

![](https://raw.githubusercontent.com/bcgov/gwa/master/img/DEV_Get_Key_2.JPG)
Figure 5: Get API Key

### Step 3: Request API access

In some cases, API owners allow all developers to have access by default. These APIs will automatically be listed for you in the 'Applications' section of the [Developer API Key app](https://gwa.apps.gov.bc.ca/). If the API owner wishes to grant access to individual developers you will need to send the API owner an email. If this is the case, within the API metadata record ([BCDC](https://catalogue.data.gov.bc.ca/)) scroll down to the 'Additional Information' section of the API metadata record. Send an email to the contact listed to request access to the API. You will need to include your GitHub account name and the API name in the email.

### Step 4: Receive an API key

Once you have confirmed that the API owner contacted step 3 has provided you with access you can click the 'Get API key' button shown in the figure above. You may be asked to log in with your GitHub account if you have not already as well as to authorize the use of your API key.

**By default, developer API keys expire after 90 days**. GWA will create a new API key for you prior to this expiry and list it in your API key list. The age of each API key is shown next to each key in GWA. You do not need to request API access again, simply adopt the new API key.

![](https://raw.githubusercontent.com/bcgov/gwa/master/img/Modal_v3.jpg)

Figure 6: Authorize API Console

### Step 5: Write code

You are now able to test the API using an API console and start developing your application.