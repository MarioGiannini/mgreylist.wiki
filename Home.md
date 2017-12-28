Greylisting is a process where emails you receive are initially rejected with a 'try again later' response.  Most spammers won't try again, but most valid email servers will.  The upside is that it reduces spam, but the downside is that it may delay receiving valid emails.  This is especially a problem with time-sensitive emails like registration codes that expire in 15 minutes.  How long the server takes to resend the email depends on that servers email.
Greylisters provide a white list where you can keep names of trusted sources, and black lists where you can keep the names of sources to always be denied.<br>

One typical benefit to greylisting is that unlike some other forms of spam protection, email messages are not list.  Either you will get your email, or the sender will be notified that the email was rejected (but almost all servers will retry at least once to get the email through).

**Note:** mgreylist is a server and client program originally created for exim around 2009.  It’s proper operation can no longer be guaranteed.  It still functions on it’s own, and the test client works.  It demonstrates a C program for Linux, using Unix sockets as well as a make file and man page file.<br>

Note that you need to install gcc and the glibc-static libraries to compile.
* Run _make_ to build the files.<br>
* Run _make install_ to install the built files.<br>
* Run _make uninstall_ to remove the built files.<br>
* Run _make tar_ to create a tar file for distribution<br>

Setting up exim to utilize mgreylistd requires changes to your exim.conf file.  The following is a bare minimum that should operate with the mgreylistd daemon, which should be placed in the acl_check_rcpt section:<br>

`       defer message = Please try again later.`<br>
         `     condition = ${readsocket{/var/run/mgreylistd/socket}\`<br>
         `     {--grey $sender_host_address \`<br>
         `     $sender_address $local_part@$domain}{5s}}`<br>