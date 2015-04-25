Welcome to the findspammerexim wiki!

IP Addresses are the key to tracking down spammers. I receive thousands of spam emails a day, and while I certainly don't have the time to track the sender of every spam email, I do spend some time targeting the really bad ones. Here's a primer on how you can do that yourself.

Every computer on the internet is represented by a numerical address called an "IP Address". The IP address consits of four sets of numbers, each separated by a "dot". Here is an example: "201.10.5.101". The example happens to belong to a company in Brazil. Each set of numbers can range from 0 - 255, giving 256 combinations for each set, with a total of almost 4.3 billion combinations (that's quite a lot, isn't it?) for all four groups. A number of possible IP Addresses are reserved for local use on your own computer, so actually not all of the combinations are used on the internet.

When you receive an email, the IP Address of the originating computer will be contained within the email, in a section of it called the "headers". Most of the headers are hidden in most email applications. Normally, you only see the sender's name, email address, the date and time sent and the subject. However, most email applications will allow you to view the complete headers. Check your email application's help documentation to find out how to do it in your case.

More than likely, you will see a number of lines in the headers that start with the word "Received" followed by a colon (":"). These are what we are interested in. As an email moves from the sender to you, it passes through several servers. Each server will add its own line in the "Received" headers. The newer lines are at the top, so the last "Received" line is that of the original sender.

You'll see something like this:

Received: from forged.example.com (slime.spammer.com [10.71.84.44]) by relay.yoyolink.net (8.8.3/8.8.3) with SMTP id GAA02044 for ; Fri, 22 Nov 1996 01:23:46 -0500
What you should be interested in is the "10.71.84.44" part, which is the IP Address of the sender.
