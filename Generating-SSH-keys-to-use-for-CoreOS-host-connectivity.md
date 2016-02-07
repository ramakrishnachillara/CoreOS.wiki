Generating SSH keys to use for CoreOS host connectivity
November 25, 2014 2:07 am in DevOps | No comments
While this is likely widely known, I figured this was worth documenting for someone that might not have done this before.  If you’ve looked at CoreOS at all you know that in order to connect to a CoreOS server it needs to be configured with your machines SSH key.  This is done through the cloud-config file which we’ll cover in much greater detail in a later post.  So let’s quickly walk through how to generate these keys on the three different operating systems I’m using for testing…

CentOS
You’ll need to have OpenSSH installed on the CentOS host you’re using in order for this to work.  Check to see if it’s installed…

![](http://i2.wp.com/www.dasblinkenlichten.com/wp-content/uploads/2014/11/image_thumb.png?resize=477%2C81)

Now let’s check to make sure that we don’t already have a key generated…

![](http://i0.wp.com/www.dasblinkenlichten.com/wp-content/uploads/2014/11/image_thumb1.png?resize=462%2C133)

There’s no .ssh folder listed in our home directory so let’s move on to generating the key. 

Note: If there was a .ssh folder already present, there’s a good chance you already have a key generated.  If you want to use this existing key, skip ahead to after we generate the new key.

Since there isn’t a .ssh folder present, let’s create a new key.  This is done with the ‘ssh-keygen’ utility…

![](http://i2.wp.com/www.dasblinkenlichten.com/wp-content/uploads/2014/11/image_thumb2.png?resize=595%2C357)

Notice here that it asked us to enter a pass phrase.  In my lab testing I always leave that blank.  If you want added security you can add a passphrase which you’ll be prompted for during login.  Now that the key is generated, we can provide the public key to CoreOS.  Let’s take a look at the public key by browsing to the directory the utility generated it in…

![](http://i1.wp.com/www.dasblinkenlichten.com/wp-content/uploads/2014/11/image_thumb3.png?resize=713%2C180)

Notice that the key has some additional information tacked onto the end.  In my case, that’s ‘jon@tools.interubernet.local’.  This is NOT part of the key and should not be provided as part of the cloud-config.  The rest of the file should be provided though.  In my case, the relevant piece of the cloud-config file would look like this…

![](http://i0.wp.com/www.dasblinkenlichten.com/wp-content/uploads/2014/11/image_thumb4.png?resize=491%2C106)

Note that the text here is obviously word wrapped.  While copying the key I’ve had some issues where certain text editors broke the string into 4 separate lines.  Make sure that the cloud-config file sees the key as only one line or this won’t work.  After the cloud-config is loaded, let’s do a quick test to make sure things worked…

![](http://i1.wp.com/www.dasblinkenlichten.com/wp-content/uploads/2014/11/image_thumb5.png?resize=692%2C142)

All done.

Mac OS X
You’re in luck here.  It’s the same process on a Mac as it is in CentOS.  There might be a slightly different folder structure but the process is identical.

Windows (Putty)
This is a little bit trickier but it’s the same concept.  You need to download another tool from the putty toolkit called ‘PuttyGen’

![](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html)

Once you have that downloaded, run it and you should get the following screen…

![](http://i0.wp.com/www.dasblinkenlichten.com/wp-content/uploads/2014/11/image_thumb6.png?resize=494%2C479)

Hit the ‘Generate’ button and then start moving your mouse around inside the ‘Key’ box…

![](http://i1.wp.com/www.dasblinkenlichten.com/wp-content/uploads/2014/11/image_thumb7.png?resize=494%2C476)

Once the key generation has complete you’ll get a screen that looks like this…

![](http://i0.wp.com/www.dasblinkenlichten.com/wp-content/uploads/2014/11/image_thumb8.png?resize=491%2C478)

Now you want to save the public and the private key.  I created a folder on my desktop called ‘keys’ and first saved the public key there (just click the ‘Save public key’ button) and then saved the private key in the same folder (same process, just click the ‘Save private key’ button).  Once this is done, you can either copy the public key from the window at the top of the generator, or open your saved public key and copy it from there.  This key needs to be configured in your cloud-config file. 

Note: Same deal applies here where there was some extra stuff after the public key. Make sure you don’t include that in the cloud-config file…

After the CoreOS host is configured with the public key, the next step is to make a Putty profile that is configured with the matching private key.  Open Putty and make a new session…

![](http://i0.wp.com/www.dasblinkenlichten.com/wp-content/uploads/2014/11/image_thumb9.png?resize=461%2C447)

Enter the IP of the CoreOS host you want to connect to and then navigate down to the sub menu ‘Data’ under the ‘Connection’ menu.  Here enter the username ‘core’ under the ‘Auto-Login username’…

![](http://i0.wp.com/www.dasblinkenlichten.com/wp-content/uploads/2014/11/image_thumb10.png?resize=462%2C449)

Next, enlarge the ‘SSH’ menu and select the ‘Auth’ menu item.  Here you can specify your private key…

![](http://i2.wp.com/www.dasblinkenlichten.com/wp-content/uploads/2014/11/image_thumb11.png?resize=465%2C448)

Once this is set, go back to the main Putty menu and save your session…

![](http://i0.wp.com/www.dasblinkenlichten.com/wp-content/uploads/2014/11/image_thumb12.png?resize=464%2C448)

Now, provided that the cloud-config has the new key you should be able to connect to your CoreOS host…

![](http://i2.wp.com/www.dasblinkenlichten.com/wp-content/uploads/2014/11/image_thumb13.png?resize=598%2C109)

I know this is a little ‘cart before the horse’ but I wanted to cover this in a quick post before we discussed actually building the CoreOS host.  That post is coming shortly!