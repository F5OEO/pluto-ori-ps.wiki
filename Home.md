# MQTT Quick reference

## General
Mqtt messages are ordered in 2 main sections : 
1. cmd : where third party gives commands to pluto
2. dt : where third party read the status of pluto

subtree is constructed with /pluto/$call

Example of status if call is F5OEO : dt/pluto/F5OEO/ this could be called the main command root.

All references are given above relative to this tree. 

Note that call should be initialized once by sendind a cmd/pluto/system/call with the call, and you should reset the device.

##
 
