# MDEReportingUserContext


<b>Summary</b><br>
MDE Reporting using the logged in user to pull information from the MDE API's. ODATA and Advanced hunting APIs are leveraged for data collection. <br><br>

<b>About</b><br>
This Dashboard is using the user's logged in Context to connect to the Defender API's and pull data directly into a PowerBi report. This is hinged on the user's permissions to be set to retrieve the data. All datasets leverage "Web.Content()" API requests to allow for the usage of Workspace Identities or Servcie principles for refresh once the report is published. There is no requirement to publish this report. It can be used with Power Bi Desktop without publishing.<br><br>  

The API endpoints that the datasets are built from are:<br>
https://api.securitycenter.Microsoft.com/api/advancedqueries <br>
https://api.security.Microsoft.com/api/alerts<br>
https://api.security.Microsoft.com/api/machines<br><br>

The advanced hunting API endpoint is used to gather datasets
1. Get the count for Unique onboarded devices 
2. Get the count of machines with a specific tags
3. Get Threat and Vulnerability Monitoring Data (ASR)
4. Get AV/EDR health data<br><br>

The api endpoint that ends in "alerts" uses an Odata query to pull alert data. It is wrapped in a JSON web request so that the auth looks the same as the hunting api endpoint.<br>

The api endpoint that ends in "machines" uses an Odata query to pull all machine data, which includes not onboarded devices. It is also wrapped in a JSON web request so that the auth looks the same as the hunting api endpoint.<br>

The hunting queries get a count and then use the count to chunk the data into pieces leveraging an added index. This allows the dataset to be larger than the api query limits per request and also works around Power Bi limitations on returned values. Paging could be an alternative to this but has not been tested for this scenario. <br><br>


<b>How to Use</b><br>
To see your own data you will need to login in with an account that has access to the hunting data. If you can login to the Security.Microsoft.com portal and hunt using advanced queries your account should work for this dashboard.<br><br>

If your account does not work for this the Permissions needed can be any of the following:
1. (RBAC) Global Admin - not reccomended, it is way to much privilege
2. (RBAC) Security Admin - not reccomend, it is way to much privilege
3. (RBAC) Security Reader - Better
4. Delegated through an Enterprise Application. See reference links below - best (least privilege, but most effort to configure)<br><br><br>


To use the file you will need to <br>
1. Download the Power Bi Desktop App, make sure to get the 64 bit version
2. Download the file from here
3. Open Power Bi Desktop and then login with your account that has access to look up the data
4. On the top of the screen is a "Refresh" button. Click on it.
5. It may ask you to provide your login credentials for each of the 4 API endpoints
6. Done<br><br>

Depending on the amount of data being pulled the queries may take some time to complete. Testing has been done with environments containing around 100k endpoints and queries can take up to ~5 minutes to complete in that scenario.<br><br>


If the report is published to a Power Bi Dashboard at https://app.powerbi.com you can use a Workspace Identity or a Service Priniciple for data refresh. Licenses for published dashboards have cost associated with them and using the other idenity tools inside of Power Bi may require a specific license type. <br><br>

<b>Reference Material</b><br>
https://learn.microsoft.com/en-us/defender-endpoint/api/apis-intro<br>
https://learn.microsoft.com/en-us/defender-endpoint/api/exposed-apis-create-app-nativeapp<br>
https://learn.microsoft.com/en-us/defender-endpoint/api/api-power-bi<br>
Download Power Bi Desktop<br>
https://www.microsoft.com/en-us/download/details.aspx?id=58494&msockid=37530501908d6ddc0ae0173b91a86c85<br>

