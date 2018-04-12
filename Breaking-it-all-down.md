Let's look at the structure of the request to fetch some content from Target using the API:

`https://client-code.tt.omtrdc.net/rest/v1/mbox/my-session-id?client=client-code` 

### client-code
Those of you who have a Target account will have client code. You can find this by logging in to the UI and going to Setup > Implementation. Or by simply checking the requests being made from your web pages (if you have implemented Target here).

### my-session-id
This is important. The session ID made in the request must be generated and maintained by the initiator of the request (the application in most cases). Any printable string is fine with no spaces, ?s, or /s. 

When you make a request using the API a profile is created/maintained on the server (the Adobe Target server). And you must maintain a session ID that is consistent with the server behaviour. The session stay alive for up to 30 minutes on the server.  
 