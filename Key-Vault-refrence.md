# Move the configuration to KV

### 	Create a system identity for your App Service
### 	Update the configuration values with the new syntax
### 	Deploy your App Service/Azure function 
###	Give GET KV SECRETS access to the App identity
### 	Test your application

1 Create Azure key vault service

2. Create Secret

3. Application service need to set as managed identity

4. Access policy & set service Principal for your application

5. Remove secret from appsetting.json

5. Portal ->App service ->Setting->configuration -> Update secrete as shown below

     @Microsoft.KeyVault (SecretUri=”https://yourValut.vault.azure.net/secrets/yoursecret/yoursecreteversionInGuid)
 