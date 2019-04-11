_This is not intended for the general population. I do have one that can be used by the GP, and only unlocks their account_  

[Change-AdUserPassword](https://github.com/KnarrStudio/ITPS-Tools/blob/master/Modules/Change-AdUserPassword.ps1)

### Who is it for
The System Engineer or Admin who has the occasional user drive by and needs an account unlock/reset.

### I originally wrote the script, because:
* A user would ask me to unlock their account and not know what their username
* They asked to reset their password, but not have a password ready
* Or be remote

### What it does
1. Searches AD for Locked out accounts and displays those locked out accounts to the console.
1. The script then displays **'Enter username of account to be reset to Default'**
1. From the above list, copy and paste the user account at the prompt and it will be set to a default password that will have to be changed.

### Future versions
* Pass a password to override the default
* Pull a "secret" from the user's AD account to use as a seed for over the phone resets
* Pass an "Unlock" or "change" switch

