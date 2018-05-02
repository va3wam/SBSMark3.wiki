As with the SBSMark-2, the SBSMark3 has a generic JSON messaging interface that allows any client to connect to it. At present there are two flavours of client that we have written.

# Javascript Client
You can use pretty much any modern web browser to connect to port 80 of the SBSMark3 and you will be served up  a light version of Command Centre. This version of the Command Centre is written in a mix of HTML and JavaScript. It allows you to control the onboard LED as well as read and update the LCD on the front of the robot. Not much but it comes in handy when troubleshooting Command Centre messaging protocol.

# Java Client
The full version of the SBSMark3 Command Centre is a Java based wifi client which connects to a websocket on port 81 of the SBSMark3. This client allows you to fully control the robot and is appropriate to use when fine tuning variables as well as controlling peripherals on the robot. The code base for this remote client is located [HERE](https://github.com/va3wam/SBSMark3ControlCentre). 

# Eclipse Developer Notes 
Note that the SBSMark-2 Command Centre was developed using the Eclipse IDE and these are some notes that may prove handy if you are new to this tool chain.
* To see how to get control of preferences and other menu stuff on Eclipse for mac click [HERE](https://eclipsesource.com/blogs/2012/07/19/configuring-the-os-x-application-menu-for-swt-apps/).
* Learn about the menu application bar by clicking [HERE](http://esus.com/creating-a-jface-applicationwindow-with-menubar/).
* Helpful GUI stuff is located [HERE](https://help.eclipse.org/mars/index.jsp?topic=%2Forg.eclipse.platform.doc.isv%2Freference%2Fapi%2Forg%2Feclipse%2Fjface%2Fwindow%2FApplicationWindow.html).

