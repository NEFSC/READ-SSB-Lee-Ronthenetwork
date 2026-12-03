# Part 0 - Using R on the Network

NEFSC has moved away from the containers setup. If you want to read about it, browse the repository at this point [97737b09](https://github.com/NEFSC/READ-SSB-Lee-Ronthenetwork/commit/97737b0919a03de4aee223e82851acc502403e1f)

# Part 1 - Using R on the Cloud

1. Currently the only "persistent" option for your [.Rprofile](https://github.com/NEFSC/READ-SSB-Lee-project-template/blob/main/R_code/project_logistics/.Rprofile_sample)  your working directory (see it with ``getwd()``)

2. You will have access to an Rstudio development environment. If you so desire, you can execute scripts or unix commands from the ``Terminal`` tab. 


# Part 2 Github

For info on the github and containers, browse [e13db3](https://github.com/NEFSC/READ-SSB-LEE-On-the-servers/tree/e13db394775c439fe03c14d2809bb90b5911471e)

This works for connecting over https. I have no idea what to do if you want to connect over ssh.

## Make a personal access token

These instructions are functional as of on Dec 03, 2026 and works on the Rstudio on cloud.

1. Sign into your github account.  In the top right, click the down arrow next to your profile pic and go down to settings.
2. On the left hand side, select developer settings.
3. Click Personal Access Tokens and generate a new classic token.  Change the expiration to "30 Days". Give it all the permissions. Or some. I don't know.
4. Copy and Paste the that token somewhere safe, like KeePass.  Don't lose it. 
5. Use the "Configure SSO" dropdown to authorize it for your organization.


Note: If you have already created a repo you would like to access, you will need to use the corresponding token to gain access to your repo not a new one. 

## Storing the personal access token on the servers
We need to store the personal access token on the servers. This is a great mystery. A great mystery indeed.

Open a terminal inside Rstudio and set you user.name and user.email
```
git config --global user.name your_github_user_name
git config --global user.email your_email@noaa.gov
git config --global credential.helper store
git config --list
```

In Rstudio's console type:
```
gitcreds::gitcreds_set()
``` 
and paste in your token. I'm not sure if this persists if you "start fresh" from the Rstudio Gateway tile. My guess is not.



I have not tried these yet:

1. Try adding adding 
```
GITHUB_PAT=<your_pat_here>
```
to the end of your .Renviron file.

2.  Try adding :
```
Sys.setenv(GITHUB_PAT = "<YOUR_PAT_HERE>")
```
To your .Rprofile.  One of these will work, but we're not exactly sure which.



# Part 3 - Rendering Rmarkdown

You might have trouble rendering Rmarkdown files to .pdf on the network due to missing LaTeX packages:
```
This is pdfTeX, Version 3.141592653-2.6-1.40.29 (TeX Live 2026) (preloaded format=pdflatex)
restricted \write18 enabled.
entering extended mode! LaTeX Error: File `endnotes.sty' not found.
```

The solution is to do this in Terminal:  
```
tlmgr init-usertree
tlmgr --usermode install endnotes
```

This worked on containers, but on cloud there has the 2023 version of pdftex:
```
This is pdfTeX, Version 3.141592653-2.6-1.40.25 (TeX Live 2023/Debian) (preloaded format=pdftex)
```

This might work:
```
tlmgr --usermode \
  --repository https://ftp.tu-chemnitz.de/pub/tug/historic/systems/texlive/2023/tlnet-final \
  install endnotes
```
Each finished TeX Live year is archived as a tlnet-final directory on the historic mirrors. Karl Berry gave the TU Chemnitz historic mirror for this purpose, noting that you have to include the trailing /tlnet-final because the directory is not named "tlnet". 


# Part 4 - Other tips

## Terminal (Command line) access

You have access to a unix terminal from inside Rstudio. Use the "Terminal" tab (next to console).

## One of your processes is frozen? 

1.   Use ``top -u <yourid>`` to lookup the process id. Replace ``<yourid>`` with your network id.  
2.   Use ``kill -9 <pid>`` to kill the process number ``<pid>``

This also might be useful if Rstudio hangs indefinitely on loading
    
## How much memory is available?

To see the amount of memory available use  "free -g"

![free](/images/free_memory.jpg)

Only look at the available column, in this case that's 115 gigabytes.


## Play nicely with others


If there are alot of other things running on the server, you can do this:
```
nice R < "your script here.R" --no-save
```

or 

```
nice Rscript my_fancy_rcode.R
```

There's a way to set the exact level of depriortiziation, but I've not gotten it right. Default is 0. Positive numbers make your script "more nice" (so lower priority). You can't set negative numbers as a regular user. 


## Moving files with SCP

You might want to move files around on the network.  SCP from the command line might be nice, because you can automate it.  The syntax is

```
scp /full/path/of/files/to/move server:/full/path/of/destination
```
this might useful to put something onto the ftp server or put it into someone else's network folder.


## Use batch files to do jobs  

For Rscripts that take along time to run, you should either run them from the command line with: 

```
Rscript my_fancy_rcode.R
```
Or put them into a batch file and execute a [batch file](batch_RF_run.sh).  


    
# Stuff

This repository is a scientific product and is not official communication of the National Oceanic and Atmospheric Administration, or the United States Department of Commerce. All NOAA GitHub project code is provided on an ‘as is’ basis and the user assumes responsibility for its use. Any claims against the Department of Commerce or Department of Commerce bureaus stemming from the use of this GitHub project will be governed by all applicable Federal law. Any reference to specific commercial products, processes, or services by service mark, trademark, manufacturer, or otherwise, does not constitute or imply their endorsement, recommendation or favoring by the Department of Commerce. The Department of Commerce seal and logo, or the seal and logo of a DOC bureau, shall not be used in any manner to imply endorsement of any commercial product or activity by DOC or the United States Government.
