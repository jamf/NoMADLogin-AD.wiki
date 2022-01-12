# Manage Secure Tokens Explanation
In Nomad Login 1.4.0 I released the `ManageSecureTokens` capability. This functionality is intended to help manage the SecureToken state on multi user machines that require encryption. 

There are two methods of bootstrapping the machine which are delved into in depth below.

## Service Account Automatic Creation
This method is the default and automatic method of NoLo getting a SecureToken service account created.

When the device is logged into for the first time and there are no current SecureToken holders due to account creation being skipped via DEP/ADE. NoLo will detect that there are no holders and create an administrator account to act as a SecureToken service account before the user account is created.

Once this service account is created it will give itself a SecureToken using the [sysadminctl binary](https://gitlab.com/orchardandgrove-oss/NoMADLogin-AD/-/blob/develop/Mechs/CreateUser.swift#L630-641).

An important note about this is that if you see failures with the initial creation of the SecureToken service account please check the system using [post login debug logging](https://gitlab.com/orchardandgrove-oss/NoMADLogin-AD/-/wikis/Support/Debug-Logging#gathering-logs-post-login). 99% of the time this is caused by a user or local admin account already having the initial SecureToken. 

## Service Account Pre-Creation
If you're in an environment where you need a local administrator account created on the machine then you'll want to pre-create it on the machine using [pycreateuserpkg](https://github.com/gregneagle/pycreateuserpkg). I specifically call this out because this creation method will not trigger the account to take the initial token.

If you currently have your local admin account pre-created AND have them enabled for FileVault I'm going to recommend you move away from that if possible. That being said it still can be accomplished. The method to accomplish this is to use two [pycreateuserpkg](https://github.com/gregneagle/pycreateuserpkg) installs defining both the NoLo SecureToken service account and your local admin account respectively. Then once both accounts are created use the [sysadminctl binary](https://gitlab.com/orchardandgrove-oss/NoMADLogin-AD/-/blob/develop/Mechs/CreateUser.swift#L630-641) command here to have the NoLo service account give itself a token. Then use the NoLo service account credentials in another command to give your local admin account a token.

## Service Account Customization
The NoLo preferences allows for customization of the NoLo SecureToken service account due to it always being visible at the FileVault login window (Apple Requirement). I would like to place a very large warning that this account is not recommend to be used to replace your local admin account. The password will be randomized every time a user creation occurs via NoLo.

## Applicable Preferences
* `ManageSecureTokens` a Boolean to determine if the SecureToken management capabilites should be enabled. This utilizes a service account which can be modified from default using the below optional preferences.
* `SecureTokenManagementEnableOnlyAdminUsers` a Boolean to determine if the SecureToken service account should only enable administrative users created with NoMAD Login.
* `SecureTokenManagementIconPath` a String to determine the path of the icon to be used for the user, default is `/Library/Security/SecurityAgentPlugins/NoMADLoginAD.bundle/Contents/Resources/NoMADFDEIcon.png`
* `SecureTokenManagementOnlyEnableFirstUser` a Boolean to determine if the NoMAD Login should only enable the first user that is eligable for a SecureToken, and delete the service account afterwards.
* `SecureTokenManagementFullName` a String to define a custom Full Name for the SecureToken service account, default is `NoMAD Login`
* `SecureTokenManagementUID` an Integer or String to define a custom UID for the SecureToken service account, default is `400`
* `SecureTokenManagementPasswordLocation` a String to define a custom password storage location for the SecureToken service account password, default is `/var/db/.nomadLoginSecureTokenPassword`
* `SecureTokenManagementPasswordLength` an Integer to define a custom SecureToken service account password length, default is `16`
* `SecureTokenManagementUsername` a String to define a custom username for the SecureToken service account, default is `_nomadlogin`