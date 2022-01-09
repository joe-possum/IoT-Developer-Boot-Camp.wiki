In this work sheet we will revisit **Bluetooth - SoC Thermometer** and introduce the Network Analyzer tool.

Reopen the **Bluetooth - SoC Thermometer** project.  Select the .slcp file and switch to the **SOFTWARE COMPONENTS* tab.  Enter "pti" into the search box.  Scroll down to the **RAIL Utility, PTI** component under Platform / Radio.  Verify that it is selected.  This component provides the interface used by the Network Analyzer.  Since we we are working with WSTK mounted radio boards, the configuration is already entered.  If you had to add the component be sure to rebuild the application before flashing.  Flash the appication to the device.

![AdvData](files/BLE-Hands-on-Simple-Server-and-Using-Network-Analyzer/pti.png)

Click on the **Open Perspective** icon (1) and select **Network Analyzer** (2) from the dialog.

![AdvData](files/BLE-Hands-on-Simple-Server-and-Using-Network-Analyzer/open-na.png)

Notice that the **Network Analyzer** perspective is now active (3).  Right-click on the WSTK in the Debug Adapters pane (4) and select **Connect**.

![AdvData](files/BLE-Hands-on-Simple-Server-and-Using-Network-Analyzer/connect.png)

Note there is a subtle change in the icon for the WSTK, the symbol is now shaded blue.

![AdvData](files/BLE-Hands-on-Simple-Server-and-Using-Network-Analyzer/connected.png)

We can beging collecting data from the PTI.  Right-click on the WSTK again.  Select **Start Capture**.

![AdvData](files/BLE-Hands-on-Simple-Server-and-Using-Network-Analyzer/start.png)

Studio is now recording every packet transmitted and received by the radio.  This is done via a parallel connection to the radio hardware without the need for software running on the MCU core.  Packet captures can be very valuable in debugging unexpected interactions.  The plot near the top, (5), shows radio activity vs time.  The **Events** pane at the bottom (6) shows a terse decoding of each raw packet.  The **Transaction** pane above (7) indicates decoded transactions which involve multiple raw packets.  The **Event Detail** pane (8) will display full decoding of the currently selected event and the **Hex Dump** pane displays the raw event.  Events in this context mean packets from the PTI.  The Event encapsulate the actual over-the-air packet with additional meta-data.

![AdvData](files/BLE-Hands-on-Simple-Server-and-Using-Network-Analyzer/capturing.png)

Since the data device is simply transmitting a connectable scannable advertisement, we can stop collecting aftwe a breif interval.  Once again right-clicking on the WSTK and selecting **Stop capture**.

![AdvData](files/BLE-Hands-on-Simple-Server-and-Using-Network-Analyzer/stop.png)

By clicking and dragging across the event timeline, it is possible to zoom in.

![AdvData](files/BLE-Hands-on-Simple-Server-and-Using-Network-Analyzer/zoom-1.png)

Until clusters of packets separated by the advertising interval can be observed.

![AdvData](files/BLE-Hands-on-Simple-Server-and-Using-Network-Analyzer/zoom-2.png)

![AdvData](files/BLE-Hands-on-Simple-Server-and-Using-Network-Analyzer/zoom-3.png)

![AdvData](files/BLE-Hands-on-Simple-Server-and-Using-Network-Analyzer/zoom-4.png)

