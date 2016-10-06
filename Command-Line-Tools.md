SQLShare-Client comes with a set of command line tools to let you manage your datasets outside of a browser.  To install the SQLShare client, run the following command:

> sudo pip install sqlshare_client

There is some configuration you'll need to do to get started:

* Register an "application" with the SQLShare server.  

> For the test server, you can do so at https://rest.sqlshare-test.s.uw.edu/o/applications/register/
> You can use any name you'd like, but something like "&lt;your name>'s command line tools" is suggested.
>
> The Client type should be "Confidential"
>
> The Authorization grant type should "Authorization code"
>
> The Redirect URIs should be "oob://oob".

* Create a credentials file on the computer you'll be running the scripts.  This should be a file named .sqlshare-rest-credentials.conf in your home directory.

The file should look like this:

> OAUTH_ID: &lt;the Client id for the application you just registered>
> 
> OAUTH_SECRET: &lt;the Client secret for the application you just registered>
>
> SERVER:https://rest.sqlshare-test.s.uw.edu
>
> REDIRECT_URI:oob://oob

* Give your "application" access to your data on SQLShare.  To do so, run one of the SQLShare scripts. sqlshare_whoami  is a good one to start with.  When you run a sqlshare script for the first time, it will print this:

> You need to give this application access to your data.
>
> Visit the URL below to continue, and then enter the code below.

Follow the link it gives you, and click on the blue Authorize button.  Copy the code, go back to your terminal, and paste it in.  After you hit enter, your username should be displayed.

