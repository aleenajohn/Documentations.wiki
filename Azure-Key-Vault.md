## Azure Key Vault

Azure Key Vault is a tool for securely storing and accessing secrets. A secret is anything that you want to tightly control access to, such as API keys, passwords, or certificates. A Vault is logical group of secrets

**Step 1:** Create a Key Vault in Azure
Login > Click New > Key Vault > Create 

Note down the URL of your key vault (DNS Name). You will need it later.

(Image link)

**Step 2:** Create a Secret
In the Azure Key Vault settings that you just created you will see a screen similar to the following. Click Secrets, followed by Add button on the top right. 

(Image link)
Type in your secret details: 
(Image link)

**Step 3:** Register an Azure Application and create Keys
Azure Portal > Azure Active Directory > App Registrations > New 

(Image link)

Note down your details. Remember, your client id is same as Application ID.

(Image link)

Portal > Your Key Vault > Access Policies > Add New > Select Principal:

(Image link)

Let's say you have a server where you intend to access the key from. You can use the server's hostname as the key description. If this server is compromised, you can revoke the access to AKV by simply deleting this key. That's neat!!!

(Image link)




Refer the link  : [azure key vault](https://www.attosol.com/azure-key-vault-an-introduction-with-step-by-step-directions/)