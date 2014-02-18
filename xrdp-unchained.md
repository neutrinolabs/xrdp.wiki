RDP traditionally is a chained protocol.  What is chained?
Chained is one draw operation is performed at the client for each draw operation on the server.
When an application on the server fills a rectangle, the client fills a rectangle.
When an application draws a line, the client draws a line.
There is a one to one ratio with client and server.
For well behaved traditional applications, this is a very efficient way to remote the applications.

As desktops become more bitmap / alpha blended oriented, this becomes problematic because we end up falling back to chained bitmap drawing.  Chained bitmap drawing should be be user as a default when we can't remote the drawing operation another way.
