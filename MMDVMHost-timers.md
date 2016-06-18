The new **CallHang** parameter controls the DMR talkgroup hang time. This is the amount of time after the end of a transmission that is reserved for replies using the current talkgroup.  

 A radio that is correctly set for polite access (colour code free) will be able to transmit during this period if it is using the same talkgroup. A radio set to a different talkgroup will receive a channel busy message. This is a standard feature of commercial DMR repeaters that was not previously implemented on MMDVM. It helps prevent a call in progress on one talkgroup being interrupted by a user trying to use a different talkgroup.  

 At the end of the **CallHang** period the repeater then changes to the idle state for the duration of the **TxHang** parameter. During this period any radio is allowed to transmit. When the **TxHang** period expires the repeater turns off its transmitter. 
 

 The **ModeHang** parameter then controls how long the repeater remains locked onto the current mode. (DMR / Dstar / YSF) . After the **ModeHang** period has expired the repeater will accept any mode. 
 

 Colin G4EML