# Welcome to the ITPS-Tools wiki!

Using PowerShell to help with administrative tasks.  Or small scripts that can be run by users to help with troubleshooting when calling the help desk for support.  

One of the problems I have had with this is that I haven't really had a clear sense of where I wanted to go with it.  The above statement is the vision, but I am not sure if it is in focus. Titles seem to change and maybe some of it is from the lack of understanding of how github works in some ways.  I also started this on my own repository, but changed it to the "team" site - KnarrStudio.  Needless to say that has created some duplicates and over the past couple of weeks, I have been trying to clean this up.

## IT PowerShell - Tools:
The idea behind these tools are as follows:
1. Create a series of tools that can be used to help in the day to day tasks or troubleshooting.  I would like to see maybe a menu system put together for some.  Where others would be only used for automation.
2. Collaborate on tools or troubleshooting.
3. Give a home to scripts and remove the bad, unused or "v1.,v2,v3,org,good" versioning from the workplace share or c:\temp
4. Better learn the value of GitHub

## Branches and templates 
- ### Master Branch: 
  This is obviously the main branch and should be kept as close to working tools as possible.  It should be sanitized from any possible company related information.

- ### Development:
  This is the default branch.  I found that to many times I was breaking things in the Master and the dev was never updated.  Now the Dev branch will get all of the updates, and then it can be committed to the Master when it is working.
    
- ### Branches:
  Used to create new tools or work on ones that are in progress.  The branches should be titled something meaningful, so that the work being done can be focused.
    
- ### Templates:
  All scripts, modules and functions need to use the template, which I will get into the code soon. 
  Below is a sample of the header.  This is so that others who run across the script can find source and possible updates.
```
          <#
         .SYNOPSIS
          Quick blurb about the script 

        .DESCRIPTION
        Use this for larger scripts that need more details.  Just use the SYNOPSIS for short scripts

        .OUTPUTS
        Describe the way you will get the output.  Screen, Console, or file and location
 
        .EXAMPLE
        <Example goes here. Repeat this attribute for more than one example>
 
        .NOTES
        Author:          Your Name - Take credit if it is yours, give credit if it wasn't yours
        Editors:         Your Namme - Take the credit
        Last Edit Date:  3/6/2018
        GitHub Location: ITPS-Tools/Modules/Get-InstalledSoftware.ps1
        #>
```
