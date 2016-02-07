Generating SSH keys to use for CoreOS host connectivity
November 25, 2014 2:07 am in DevOps | No comments
While this is likely widely known, I figured this was worth documenting for someone that might not have done this before.  If you’ve looked at CoreOS at all you know that in order to connect to a CoreOS server it needs to be configured with your machines SSH key.  This is done through the cloud-config file which we’ll cover in much greater detail in a later post.  So let’s quickly walk through how to generate these keys on the three different operating systems I’m using for testing…

CentOS
You’ll need to have OpenSSH installed on the CentOS host you’re using in order for this to work.  Check to see if it’s installed…

![](http://i2.wp.com/www.dasblinkenlichten.com/wp-content/uploads/2014/11/image_thumb.png?resize=477%2C81)