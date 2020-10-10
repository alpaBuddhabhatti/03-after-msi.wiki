# Using Manage identity ,removing hardcoded connection string .



###  1 Enable Managed Identity for your application/app service
          
          az webapp identity assign --resource-group ****yourresourcegroup**** --name ****youAppicationname****
### 2.Configure Azure SQL Database to grant access to the new identity
          
         az sql server ad-admin create --resource-group ****yourresourcegroup**** --server-name ****youServername**** --display-name ****youDBname**** --object-id **** copy this from step 1  look like 2411e2c3-47cb-4fb4-b487-730b1fc4f5c6****

### 3 Update application/app service code

      3.1 Remove user id and password from SqlDataConnection (removing credential from webapp).

            <!– code Config change -->
            <add name="SqlDataConnectionMsi" 
              connectionString="data source=yourdatabase.database.windows.net;
             initial catalog=yourdatabaseName;persist security
            info=True;MultipleActiveResultSets=True;" />


      3.2 Install-Package Microsoft.Azure.Services.AppAuthentication 
         
      3.3 Update SqlConnection to use AAD access token for authentication 
          <!– code Repository -->
           var connectionstringMsi = ConfigurationManager.ConnectionStrings["SqlDataConnectionMsi"].ConnectionString;

            // configuring MSI
           var accesstoken = (new AzureServiceTokenProvider()).GetAccessTokenAsync("https://database.windows.net/").Result;
            db = new SqlConnection() {
                         AccessToken = accesstoken,
                         ConnectionString = connectionstring
                           };


           


