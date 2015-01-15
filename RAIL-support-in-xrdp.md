RAIL, Remote Application Integrated Locally, is used on RDP systems to server up applications to RDP clients without the user necessarily knowing that their application in not local.

Rather then remote ing the whole desktop, RAIL sessions only remote the windows create by the application or applications that start in the session.

There are two areas of interest of RAIL in xrdp.
* directly accessing RAIL applications on the xrdp server.
* indirectly accessing another RAIL RDP server through the xrdp proxy.

