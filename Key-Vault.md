# Using Keyvalut storing secrete.

### 1 Create a new Vault in Azure Key Vault 
### 2.	Move the Redis cache connection string to the new Vault (as a new secret) 
### 3.	Register Application with Azure Active Directory. ( From here Client id and secrete id can be get.(setting ->key))
### 4.	Configure Application  code .Packages 
### -	Remove Redis cache connection string from configuration 
### -	Add support to load the connection string from Azure Key Vault 

### Following two packages need to installed 

     Microsoft.IdentityModel.Clients.ActiveDirectory
     Microsoft.Azure.KeyVault



# ### Code change

### <!-- 1 config .>

    <add key="ClientId" value="9fdd9d6d-7df7-4bbf-91f7-8d5336f3501a" />
    <add key="ClientSecret" value="vd60V1TsPxWRIkS8ToyVmmmL06ABRcsXdSPbjmFoAPI=" />
    <add key="CacheConnectionSecretUri" value="https://yourvault.vault.azure.net/secrets/yoursecretename/yoursecretversion_GuidId" />

### <!--2 global>

            var kv = new KeyVaultClient(new KeyVaultClient.AuthenticationCallback(KeyVaultService.GetToken));
            var sec = kv.GetSecretAsync(WebConfigurationManager.AppSettings["CacheConnectionSecretUri"]).Result;
            KeyVaultService.CacheConnection = sec.Value;


### <!-- 3 KeyVaultService static class -->
using Microsoft.IdentityModel.Clients.ActiveDirectory;
using System;
using System.Threading.Tasks;
using System.Web.Configuration;

namespace MyappNamespace
{
    public static class KeyVaultService
    {
        public static string CacheConnection { get; set; }

        public static async Task<string> GetToken(string authority, string resource, string scope)
        {
            var authContext = new AuthenticationContext(authority);
            ClientCredential clientCred = new ClientCredential(WebConfigurationManager.AppSettings["ClientId"],
                        WebConfigurationManager.AppSettings["ClientSecret"]);
            AuthenticationResult result = await authContext.AcquireTokenAsync(resource, clientCred);

            if (result == null)
                throw new InvalidOperationException("Failed to obtain the JWT token");

            return result.AccessToken;
        }
    }
}


### 4) Consuming in side code .

        private static Lazy<ConnectionMultiplexer> lazyConnection = new Lazy<ConnectionMultiplexer>(() =>
        {
            string cacheConnection = KeyVaultService.CacheConnection; // ConfigurationManager.AppSettings["CacheConnection"].ToString();
            return ConnectionMultiplexer.Connect(cacheConnection);
        });  

