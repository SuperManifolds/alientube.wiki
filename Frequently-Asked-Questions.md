###Why do you want to access pay.reddit.com?
For security purposes extensions can only use HTTPS to communicate with other websites and reddit only has HTTPS through the pay.reddit.com subdomain.

###Why am I getting "SyntaxError: Unexpected end of input" ?
Most likely you are running some sort of browser extension or setting that is interrupting the requests to reddit.com. For example extensions like "Disconnect" that try to prevent cross site communication. You will have to whitelist youtube.com from these extensions or disable them for it to work.  
  
Furthermore if you are running "Adblock" you must disable the "Antisocial" feature that turns off social media buttons as this blocks connections to reddit.com
  
###I click videos in the "Related" section and the comments doesn't load.
This issue has been resolved in version 0.9.6 so make sure you have updated.
The solution does unfortunately not work for Firefox because of the way extensions interact with the webpages.  
Please follow these steps:  
1. Enter ```about:config``` in the Firefox address bar.  
2. Find the entry called ```browser.history.allowPushState```  
3. Double click it to disable it.  
  
###How do i login to vote and comment?  
Just login to Reddit the way you usually do on Reddit.com, the extension will borrow your login credentials from your browser cookies. This is why the extension requests your browser permission to reddit.com on installation.  

###I am logged in to Reddit but I still cannot vote or comment  
To access your Reddit.com cookies certain conditions must be met to adhere to the privacy restrictions of browsers.  
In Google Chrome or Chromium make sure third party cookies are enabled by disabling the following setting:    
Menu → Settings → _(Scroll to the bottom)_ Content Settings → Block third party cookies and site data  
  
Alternatively if you wish to keep this setting enabled you can make an exception by going to the same location and clicking the __Manage Exceptions__ button. Under __Hostname__ enter:
``` [*.]reddit.com ```
Make sure __Behavior__ is set to __allow__ and click done.
  
I have tried [contacting Google](https://code.google.com/p/chromium/issues/detail?id=329116&thanks=329116&ts=1387252650) about this issue and so far have received no response.
  
  
***

In Apple Safari you need to make sure the __Remember Me__ checkbox on reddit.com is ticked. This is because Safari does not let extensions access session cookies.