# Deep Dive Into SIEM

## Create Account

### Create

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/bd904734-d760-41cf-926f-393aeb900c71)

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/9674fb04-31d7-47f4-b4e9-48b15a1d8938)

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/1fdfb8d9-98de-4e76-89bb-279f4f401235)

### Log-In

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/d0858a18-95fa-442f-be96-90ecfacab0e5)

### Courses

> Single Subject Course

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/4f221568-aba5-4259-a128-b0b9c9a0c4fb)

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/a53f44f0-99bc-4963-a9ee-ac9fa6457be0)

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/28be0031-0eb1-46c7-bae8-f15a79959cb2)

## USING FIELDS

> Go to `Buy Now`
>
> Fill the Details and Click on `Update`
>
> Fill the Coupon Code : `SplunkPledge`
>
> Select Apply

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/32f5c886-e9b4-48b3-bca6-f7861cd1b899)

> Then Click on `Complete Order`

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/88352bfe-eacc-4c50-909f-80ece7711812)

### Access : `USING FIELDS`

> Click on **Using Fields**

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/97f566f2-cb7c-4e20-9b66-8fa81fc53ff5)

> ENABLED

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/179d65bd-a564-4e2e-b3b3-cbfaa4e30fda)

### LAB Connection

- Lab Connection Info :

  - Access labs using the server URL, user name, and password shown in your lab environment

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/3c16ab59-9360-4c8b-9297-c364d55f1655)

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/c8913703-93c8-4c2c-99db-e875b48b25a8)

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/92a069dc-d60f-4c26-93dd-72d1d757e955)


***
***


### Lab Exercise 1 – Use Fields in Searches

- Description

  - Configure the lab environment user account. Then, explore how using fields and fields with operators can change search results. Additional tasks will test your knowledge of the rename and fields commands.


***


#### TASK - 1 : Log into Splunk and change the account name and time zone.

> Go to `powerUser` menu 
>
> Select `Account Settings`
>
> Add Details
>
> Click `Save`
>
> `Refresh` the Page

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/c68a3a0d-a709-4ee8-ac9e-ef1a0fbd7469)

> Navigate to `UserName` and `Preferences`

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/424d2341-923f-4370-b155-936201bd3369)

> Select `Time Zone`
>
> Click `Apply`

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/282b8c8b-8f68-473c-9e2c-858e7d8800de)

> `UserName` > `Preferences` > `SPL` Editor > Search `auto-format` > `Enable` It 
>
> Click `Apply`

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/40b65ed2-5b5c-4653-9a8f-1fc962093099)

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/c55f7aab-a51c-46e4-aedf-bf393fd06e35)


***


#### TASK - 2 : Use the Fields sidebar to examine search results.

> `Apps` > `Search & Reporting`

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/97eae7f3-6b8c-4639-9759-31a4643ae617)

- `index=web sourcetype=access_combined`

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/7b5e0b06-66b5-42c0-8219-a3239f305b7f)

- `index=web sourcetype=access_combined action=purchase`

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/dc8b0453-87df-44a8-90f6-94e2adb8cbe2)

> Interesting Fields : `product_name`

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/7c7d3326-3566-456f-9cad-39384c431f44)

> Interesting Field : `sale_price`

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/1504bed5-5162-48d7-8fd3-0fc3eb14657c)

> On Selecting Yes, the Field is now in `Selected Fields`

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/381ca6eb-a9b2-40fc-a8e9-dd7fc9803212)

> Select the Highest Value from the Values (highest number of purchases)

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/6b778c89-69f7-46a3-958a-75ac94889b66)

> Interesting Field : `categoryId`

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/327f1714-da32-4aba-a7e2-b07bdb699847)

***

#### TASK - 3 : Compare results from searches using the !=, NOT, and =* field expressions.

> Time Range : `Yesterday`
>
> `index=web sourcetype=access_combined`
>
> - Number Of Events : `4790`

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/8203b5e9-77da-47bd-9d1b-74cc64b19360)

> Time Range : `Today`
>
> `index=web sourcetype=access_combined`
>
> - Number Of Events : `336`

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/7f8238b5-25f3-4aae-bee8-21c89c37c9c7)

> Interesting Field : `action`

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/04758fe5-265b-4058-9881-bdf493d782b1)

> With `Actions` Field (Filtering)
>
> `index=web sourcetype=access_combined action=*`
>
> `2373`

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/dcee6501-62ba-43a4-99e2-dd9380b11000)

> Without `Actions` Field (Filtering)
>
> `index=web sourcetype=access_combined NOT action=*`
>
> `2417`

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/e3a95cf3-c365-41b7-a4e0-e698d714e8ae)

> Now, while adding up both the events (with and without Actions Field) : 
>
> `2373 + 2417 = 4790`
>
> `4790` is the Total Number of events we found earlier.
>
> ![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/8203b5e9-77da-47bd-9d1b-74cc64b19360)

> Action Field Containing only Purchases 

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/25bf4bee-8261-4a1c-99b2-28974c70829e)

- Saving Search as a `REPORT`

> Click on `Save As`
> 
> Click `Report`
>
> Give a `Name` and `Save`

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/25e5f5aa-6baf-4135-b728-59daec3a31a0)

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/572313fe-436a-4e02-8bee-493bc2fb8a78)

- Viewing Reports

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/b9ceed3f-b93c-493f-8681-3101d1a8b82f)

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/9b20b035-5a89-499c-831c-b8857ce500b1)


***

**Scenario** : SecOps wants a list of authentication failure events associated with admin roles over the last 60 minutes.

***

#### TASK - 4 : Use keywords, field expressions, and the fields command to filter for specific events

> Time Range : `last 60 minutes`
>
> `index=security sourcetype=linux_secure`

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/ec5bece0-43d9-4b2d-8d28-7f78503913ad)

- To get Failed and Invalid details

> `index=security sourcetype=linux_secure  invalid  Failed`

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/54de928e-f454-467e-8439-8e61bc2576f1)

- User begining with Admin

> `index=security sourcetype=linux_secure  invalid  Failed admin`

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/0771c682-611d-4427-b9f0-e1c5d7f9a8bc)

- Using `|field` command to extract only the `user`, `src_ip`, and `app` fields
 
  - `index=security sourcetype=linux_secure`
`| fields + src_ip, user, app`

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/8e9ea39f-d36b-4c77-a08b-b015ed079fb4)

- Save Report : `L1S2`

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/66f146e4-6e61-4656-b199-ead35770475b)


***

#### TASK - 5 : Complete the missing portion of a search with the rename command

This search finds purchase events from the online sales data that encountered a server problem (status>399.) Complete the <missing> portion of this search so that the clientip field is renamed to "Customer IP", the host field is renamed to "Web Server", and the status field is renamed to "HTTP Status." Run this search over the Last 4 hours.

> Given : 
>
> index=web sourcetype=access_combined action=purchase status>399 
>
> | table clientip host status 
>
> | <missing>

> CHANGED : 
>
> index=web sourcetype=access_combined action=purchase status>399 
>
> | rename clientip as "Customer IP", host as "Web Server", status as "HTTP Status"

> Time Range : `last 4 hours`

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/5e39f160-f33b-496d-8bb0-96ef063b24ec)

- Save Report : `L1S3`

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/4e9f1d9d-3507-42b4-8457-8c86e5f1e5d7)




***
***


### Lab Exercise 2 – Compare Temporary vs Persistent Fields

- Description

  - Perform search-time field extractions using the `erex` and `rex` commands

***

#### TASK - 1 : Use the erex command to extract temporary fields and include events based on pattern matching

> Search : `index=security sourcetype=linux_secure port`
>
> Time Range : `Last 7 days`

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/b30ff67e-5821-485e-a4a1-50d5318fa926)

- Containing `Failed` events

  - `3254` events

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/0d4f7e69-775f-4e9f-ac28-24b5e36fbb05)

- Containing `Accepted` events

  - `155` events

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/e4971703-3033-4a8b-9ad6-ea3e7cb6c708)

- Creating a Field : `event_description`

```
index=security sourcetype=linux_secure 
| erex event_description examples="Accepted password, Failed password"
```

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/b99f81d8-b2e7-4765-949c-b10e8cfaf78c)

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/593498e8-6dd0-430f-a9f9-be88d6225aef)

- The stats command uses the count function to count the number of ports (src_port) for each value of event_description

```
index=security sourcetype=linux_secure 
| erex event_description examples="Accepted password, Failed password"
| stats count(src_port) by event_description
```

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/6cb0b9d0-6fd1-4df8-bbe3-808cf03a3994)

- Save Report : `L2S1`

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/6d67be32-7b0c-48b4-b676-8238077f9525)


***

#### TASK - 2 : Use the rex command to improve your search results from Task 1

Insert an erex command after the basic search that will create a new field called “port”. Provide it with three port examples including 22. Edit the stats command so that it now counts port values instead of src_port values.
```
index=security sourcetype=linux_secure
| stats count(port) by event_description
| erex port examples="22, 80, 88"
```
![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/bf9b7868-24ba-4ef6-abe7-a37d9d2a0834)

- Replacing with `|rex`

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/7a42308a-ac56-4dfe-af3f-6839bd3c4502)

- Save Report : `L2S2`

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/bffefa96-8333-4ae5-a6a8-3d4347a7b564)


***


***


#### REPORTS CREATED 

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/ad83afaf-b6e3-45f7-8ba3-cab163c1d4f8)

# CERTIFICATE

## USING FIELDS

![image](https://github.com/NANDITHA90/CYBER-LAB-9/assets/85455463/79cbf561-b440-4531-9461-77f76d1c7ba5)






























































***


***
