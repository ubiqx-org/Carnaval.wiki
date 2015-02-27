SMB2 protocol negotiation is more complex than it needs to be.

Negotiation can be initiated using either an SMB1 SMB_COM_NEGOTIATE request
or an SMB2_NEGOTIATE request.  The server may respond by accepting an SMB1
dialect, accepting a specific SMB2 dialect, accepting any SMB2 dialect,
rejecting all dialects, or dropping the connection.

Let's break that down a bit.

# The Simplest Case

The supposedly "simple" case is that of an SMB2 client negotiating an SMB2
dialect with an SMB2 server.  It should be simple, but there are some
gotcha's to consider, so let's consider them.

## The Simplest of the Simple Cases
* The SMB2 NEGOTIATE Request message is described in
[\[MS-SMB2; 2.2.3\]](http://msdn.microsoft.com/en-us/library/cc246543.aspx).
* The SMB2 NEGOTIATE Response message is covered in
[\[MS-SMB2; 2.2.4\]](http://msdn.microsoft.com/en-us/library/cc246561.aspx).
* Server-side handling of an SMB2 NEGOTIATE Request is in
[\[MS-SMB2; 3.3.5.4\]](http://msdn.microsoft.com/en-us/library/cc246768.aspx).
* Client-side handling of an SMB2 NEGOTIATE Response is in
[\[MS-SMB2; 3.2.5.2\]](http://msdn.microsoft.com/en-us/library/cc246682.aspx).

In the simplest of the simple cases, the client will send a correctly
formatted SMB2 NEGOTIATE Request, and the server will accept one of the
requested dialects.  The server's job is to select the greatest dialect that
it implements from the list of dialects sent by the client. If the server
doesn't support any of the listed dialects, it should send an error response
with error code STATUS_NOT_SUPPORTED.

Keep in mind that SMB3 dialects are actually SMB2 dialects that have been
blessed by the marketing department, so SMB2 and SMB3 dialects are all just
flavors of the same shampoo.

[What if it's an SMB1-only server?]

### Malformed Request

See
[\[MS-SMB2; 3.3.5.2.6\]](http://msdn.microsoft.com/en-us/library/cc246763.aspx)

### Oddities
According to
[\[MS-SMB2; 3.3.5.4\]](http://msdn.microsoft.com/en-us/library/cc246768.aspx):

* If the `DialectCount` of the SMB2 NEGOTIATE Request is 0, the server must
send an error response message with error code STATUS_INVALID_PARAMETER.
It's not polite to send an empty offer.
* If an SMB2 server receives a _second_ SMB2 NEGOTIATE request after it has
already negotiated a dialect, it should **not** send an error reply, but
should instead drop the connection (abruptly and without apology).

# The Not So Simple Cases
