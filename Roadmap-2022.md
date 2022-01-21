## Gluu SAML IDP 2022 Roadmap

 
### 1 - Objective 

   New Years for businesses usually come with new goals. Our objective here is 
to do an assessment and inventory from a customer centric point of view of 
essential , important and critical features and issues to work on for the upcoming
year. This assessment will then be used to set up a roadmap for Gluu SAML IDP. 


### 2 - Lay Of The Land

 In this section, we aggregate all of the information at hand in order to achieve our 
goal. These range from commonly reported issues by customers, to sought after features
not yet implemented. This should also take account the relationship SAML IDP has with 
Gluu products in order to ensure alignment between SAML IDP and other Gluu products. 

#### 2 - 1 Runtime Errors

  We receive various support tickets, and for the ones related to SAML IDP , a common 
issue faced by customers is that of error messages displayed on web pages which are 
not descriptive enough of the underlying issue. Although too much shouldn't 
be revealed that could expose vital data to attackers , there is a need to balance that 
security need with the needs of our customers to quickly resolve issues steming from this
kind of errors. 


#### 2 - 2  SAML IDP Extensions / Enhancements

  Another common set of support tickets received related to SAML IDP are tickets related to the 
customization and extension of SAML IDP functionality. Although this is generally done by our
partners, there are some simple but vital extensions that could be part of our core offering. 
It would be nice if they could be identified and implemented.

#### 2 - 3 Existing Github issues backlog

  There is an existing backlog of Github issues for the SAML IDP Project. 
It would be important to do some re-organization and prioritization. 


#### 2 - 4 Changing Relationship To Gluu Flex 

  In Gluu 4.x and below , SAML IDP has a dependency on the oxTrust project , relying on it 
both for UI management and generation of it's configuration files. With the retirement of 
oxTrust in Gluu Flex and it's replacement by a new Admin UI, things will be a bit different.
In addition, means to manipulate SAML IDP configuration in storage (Trust relationships, etc..) 
needs to be added as a plugin/extension to the Jans Config Api. 


#### 2 - 5 Features and Enhancements Stemming From Chat Discussions

 There are and always will be feature suggestions discussed in the chat by customers , or team 
members. It would be good to do a census of the important ones in order to see if they can fit 
into a release for 2022.
An example would be a provision of various hooks that could be used to even finely 
control the authentication process by providing policy evaluation. 
Another one would be incremental additions to make our SAML IDP implementation multi-tenant. 
   
### 3 - Outline of Work Items 
