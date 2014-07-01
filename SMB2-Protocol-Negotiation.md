# The Simple Case
Well... it should be simple.

The supposedly-simple case is that of an SMB2 client negotiating an SMB2 dialect with and SMB2 server.  It should be simple, but there are some gotcha's to consider, so let's consider them.

## The Simplest of the Simple Cases
* The SMB2 NEGOTIATE Request message is described in [\[MS-SMB2; 2.2.3\]](http://msdn.microsoft.com/en-us/library/cc246543.aspx).
* The SMB2 NEGOTIATE Response message is covered in [\[MS-SMB2; 2.2.4\]]().

In the simplest of the simple cases, the client will send a correctly formatted SMB2 NEGOTIATE Request, and the server will accept one of the requested dialects.  Keep in mind that SMB3 dialects are actually SMB2 dialects that have been blessed by the marketing department, so SMB2 and SMB3 dialects are all just flavors of the same shampoo.

...but what if the server doesn't support any of the requested dialects or, worse, the request is malformed?

### No Supported Dialects

### Malformed Request

### Oddities
According to [\[MS-SMB2; 3.3.5.4\]](http://msdn.microsoft.com/en-us/library/cc246768.aspx), if an SMB2 server receives a _second_ SMB2 NEGOTIATE request after it has already negotiated a dialect, it should *not* sed an error reply, but should instead drop the connection (abruptly and without apology).

# The Not So Simple Cases
