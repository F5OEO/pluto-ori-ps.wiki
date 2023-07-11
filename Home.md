# MQTT Quick reference

## General
Mqtt messages are ordered in 2 main sections : 
1. cmd : where third party gives commands to pluto
2. dt : where third party read the status of pluto

subtree is constructed with /pluto/$call

Example of status if call is F5OEO : dt/pluto/F5OEO/ this could be called the main command root.

All references are given above relative to this tree. 

Note that call should be initialized once by sendind a cmd/pluto/system/call with the call, and you should reset the device.

## General commmands
* tx/frequency : Frequency in hertz {47Mhz..6000Mhz}
* tx/gain : Attenuation gain in db{-80..0} by step of 0.25
* tx/mute : Start/stop tx (and command PTT GPIO) : {0,1}

## Stream commands
### Stream mode
tx/stream/mode : choose stream mode of tx
1. test : generate a tone
2. pass : (default mode at reboot) : passtrough mode, pluto could be used with third party software (gnuradio ...)
3. dvbs2-ts : dvbs2 with transport stream 
4. dvbs2-gse : dvbs2 with generic encapsulation (ip over dvb)
### Modulation setting (for dvbs2 modes)
* tx/dvbs2/fec : set FEC {1/4,1/3,2/5,3/5,4/5,8/9,9/10}
* tx/dvbs2/constel : set constellation {qpsk,8psk,16apsk,32apsk}
* tx/dvbs2/frame : set frame type {short,long}
* tx/dvbs2/pilots : indicates pilots {0,1}
* tx/dvbs2/sr : set symbole rate {25000..4000000}
* tx/dvbs2/digitalgain : fine tuning of gain (db) using constellation mapping {-20..3} (works only in qpsk right now)

### Special functions (for dvbs2 modes)
* tx/dvbs2/fecmode :  {fixed,variable} FEC could be static (standard method) or could be calculated regarding the input stream. This dynamic FEC is at least the fec you set with tx/dvbs2/fec. In order to have a goid dynamic range, set fec to 1/4.
* tx/dvbs2/fecrange {0..11} : When in variable, this constraint the max fec : initial fec+fecrange
* tx/dvbs2/gainvariable : Dynamic gain regarding to fec {0,1}
### Transport stream source (for dvbs2-s mode)
* tx/dvbs2/tssourcemode : Source of transport stream {0 = udp, 1 = file, 2 = internal patern}
* tx/dvbs2/tssourceaddress : adress:port if tssourcemode=udp 
* tx/dvbs2/tssourcefile : file path if tssourcemode=file. It could be usefull to set up a nfs sharing file on your PC

## Stream status
Copmlete status is reported every second.
Most of the status is reflects the device tree commands, but there are other
* system/version : version of the current firmware. For example 0.3 is a tag version. 0.3-1-gdb8 means one commit after the tag 0.3 (intermediate version) and the actual commit is gdb8.  
* system/device : description of the pluto revision
* tx/dvbs2/queue : Number of bbframes currently in the buffer. If this number is increasing regularly, it means input stream is too high.
* tx/dvbs2/ts/bitrate : Theorical bitrate of the input stream calculated from SR and FEC
* tx/dvbs2/ts/fecvariable : Current FEC when mode is variable fec




 
 
