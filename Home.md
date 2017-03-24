# PartnerPath SFDC Integration 
## Configuring a **Connected App** 

In order to communicate between [PartnerPath] and [Salesforce], a **Connected App** needs to be configured. If you follow the steps below your [Salesforce] implementation Objects will be able to be synchronized with their [PartnerPath] equivalents.

For two-way communication (updates in the [PartnerPath] => [Salesforce] direction and updates in the [Salesforce] => [PartnerPath] direction) follow all of these steps. If only one-way communication is needed (updates in the [PartnerPath] => [Salesforce] direction) you can omit steps 6. 7. and 8. :
  
> 1\. Acquire your [Username and Security Token]

> 2\. Navigate to **Setup** and then **ManageApps**

![](https://github.com/dantmcgowan/partnerpathapex/blob/master/src/images/setup.png?raw=true)

> 3\. Navigate to **Connected Apps**; select *New*

![](https://github.com/dantmcgowan/partnerpathapex/blob/master/src/images/connected-intro.png?raw=true)

> 4\. Fill out **Connected App** details then *Save*

![](https://github.com/dantmcgowan/partnerpathapex/blob/master/src/images/connected.png?raw=true)

> 5\. Multiple items:
>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5\.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Take note of **Consumer Key** <br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5\.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Reveal and take note of **Consumer Secret** <br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5\.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Whitelist IP addresses that will you <br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;will be using for development </br>

![](https://github.com/dantmcgowan/partnerpathapex/blob/master/src/images/connected-detail.png?raw=true)

> 6\. On left panel select **Security Controls>Remote Site Settings**
 
![](https://github.com/dantmcgowan/partnerpathapex/blob/master/src/images/left-security.png?raw=true)

> 7\. On All Remote Sites panel select *New Remote Site*
 
![](https://github.com/dantmcgowan/partnerpathapex/blob/master/src/images/new-remote-site.png?raw=true)

> 8\. Enter [PartnerPath] [REST] services endpoint url
 
![](https://github.com/dantmcgowan/partnerpathapex/blob/master/src/images/remote-site.png?raw=true)


> 9\. Custom Fields on [Salesforce] Objects
>
> Custom fields for each [Salesforce] Object that will be synced in [PartnerPath] need to have a custom field to hold the [PartnerPath] unique identifier.
> We will use Opportunity to demonstrate. First on left panel select **Customize>Opportunities**

![](https://github.com/dantmcgowan/partnerpathapex/blob/master/src/images/left-customize.png?raw=true)

> 10\. Select **Add a custom fields to opportunities**
 
![](https://github.com/dantmcgowan/partnerpathapex/blob/master/src/images/add-custom.png?raw=true)

> 11\. Choose the *Text* field type
 
![](https://github.com/dantmcgowan/partnerpathapex/blob/master/src/images/field-custom.png?raw=true)

> 12\. Edit label, name, length and designate as **External ID**
 
![](https://github.com/dantmcgowan/partnerpathapex/blob/master/src/images/edit-custom.png?raw=true)

> 13\. If needed: Perform steps 10\. thru 12\. for other objects<br/>

> Do this for each object type needing sync in [PartnerPath] <br/>

> 14\. Refreshing [PartnerPath] from SFDC

+ Identify the fields you want to persist in [PartnerPath] and the counterparts they map to in [SFDC]. We have documents that identify the mapping, it is a matter of deciding what fields in particular need to persist changes on the [SFDC] side. Typically it is at least *Deal.workflow_status* and any others you may deem important. I purposely chose the [Demopath] example for this as it maps to Opportunity instead of Lead so there should be no confusion with regard to _your_ implementation. This is an example from our Demopath (not _your_) implementation:

| SFDC                                      | PartnerPath                |
|:------------------------------------------|:---------------------------| 
| Opportunity.Probability                   | Deal.close_probability     |
| Opportunity.Name                          | Deal.lead_name             |
| Opportunity.Amount                        | Deal.revenue_license       |
| Opportunity.CloseDate                     | Deal.estimated_close_date  |
| Opportunity.DeliveryInstallationStatus__c | Deal.workflow_status       |

+ Create a _Custom Setting_ object in [SFDC]. This will enable you to seamlessly move from sandbox to production without needing a code change for credentials. This Custom Setting should have three attributes: *Name*, *Token__c* and *Endpoint__c*. There should be two instances of the Custom Setting: *Acceptance* (Sandbox) and *Production*.

<h6 align="center">Acceptance (Sandbox)</h6>

| Attribute                                 | Value                                              |
|:------------------------------------------|:---------------------------------------------------| 
| CustomSetting.Name                        | Acceptance                                         |
| CustomSetting.Token__c                    | 0800a2d82e9b18eb9b150fce42de5152                   |
| CustomSetting.Endpoint__c                 | http://demopath.heroku.accept.partnerpath.net/api/ |

<h6 align="center">Production</h6>

| Attribute                                 | Value                             |
|:------------------------------------------|:----------------------------------| 
| CustomSetting.Name                        | Production                        |
| CustomSetting.Token__c                    | bb61d2e17fe81135b984b75a64e5948c  |
| CustomSetting.Endpoint__c                 | http://demo.partner-path.com/api/ |

+ Create your [Apex] Classes and Triggers

[apex class] example

[apex trigger] example

+ Add Test Coverage
See [apex source] examples.

> 15\. ¡ All Done !

## Development/Contact
[Dan McGowan]

<sub>[PartnerPath] &copy; 2017</sub>

[Dan McGowan]:<mailto:dmcgowan@partner-path.com>
[account]:https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_account.htm#topic-title
[opportunity]:https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_opportunity.htm#topic-title
[contact]:https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_contact.htm#topic-title
[lead]:https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_lead.htm#topic-title
[custom objects]:https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_custom_objects.htm
[partnerpath]:http://demo.partner-path.com/api/v1/
[salesforce]:http://salesforce.com
[sfdc]:http://salesforce.com
[demopath]:https://demo.partner-path.com
[rest]:http://www.restapitutorial.com/lessons/whatisrest.html
[apex]:https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/
[apex trigger]:https://github.com/dantmcgowan/partnerpathapex/blob/master/src/apex/triggers/PPDealUpdate.trigger
[apex class]:https://github.com/dantmcgowan/partnerpathapex/blob/master/src/apex/classes/PartnerPathREST.cls
[apex source]:https://github.com/dantmcgowan/partnerpathapex/tree/master/src/apex 
[apex tutorial]: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_qs_HelloWorld.htm
[username and security token]: https://help.salesforce.com/apex/HTViewHelpDoc?id=user_security_token.htm
