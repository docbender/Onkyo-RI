# Onkyo-RI
Control Onkyo devices is possible among others through Remote Interactive port. This port is normally used for direct communication between two Onkyo devices (ex. receiver and CD player). But why not turn on the receiver automatically when you start your own player?

[![License](https://img.shields.io/github/license/docbender/Onkyo-RI)](https://github.com/docbender/Onkyo-RI)
[![Stars](https://img.shields.io/github/stars/docbender/Onkyo-RI)](https://github.com/docbender/Onkyo-RI)
[![Issues](https://img.shields.io/github/issues/docbender/Onkyo-RI)](https://github.com/docbender/Onkyo-RI/issues)
[![Average time to resolve an issue](http://isitmaintained.com/badge/resolution/docbender/Onkyo-RI.svg)](http://isitmaintained.com/project/docbender/Onkyo-RI "Average time to resolve an issue")
[![Percentage of issues still open](http://isitmaintained.com/badge/open/docbender/Onkyo-RI.svg)](http://isitmaintained.com/project/docbender/Onkyo-RI "Percentage of issues still open")


## Connection
To connect to the RI port is used 3.5mm mono jack. Tip is for data signal and sleeve is ground (GND). Data are sent via TTL logic. So it is easy to connect RI device to 5V MCU (Arduino). Just connect data signal to some output pin and connect GND between each other. In case of stereo jack, connect tip to DATA, sleeve and ring to GND.  

## Protocol
Protocol description could be found at:
*    http://lirc.sourceforge.net/remotes/onkyo/Remote_Interactive

or with grafical representation at:
*    http://fredboboss.free.fr/articles/onkyo_ri.php .

Protocol is pretty simple for implementation. In one message is transfered 12 bit code. This code represents action for target device. Most significant bit is send first.

## Library
There are two Onkyo-RI library:
* blocking - send() method blocks other program execution until whole command is sent. It takes up to 61 ms.
* non-blocking - send() method only start command sending. The execution is handled by processing() function. This function must be called periodically with maximum 1 ms period. Function return bool value about sending status (true - data is being sent, false - nothing to sent/sending is done). Before the command is completely sent other functions can be executed. Library use internaly Arduino micros() function, so no other timer is not blocked.

## RI codes
At mentioned sites are also listed codes for Onkyo devices. Unfortunnately none of the codes is not valid for my receiver TX-8020. To determine the valid codes I wrote a simple loop for Arduino (more below) that goes through the whole 12bit code range (0x0-0xFFF). Results are listed below commands.

### TX-8020 receiver 
Codes are valid for TX-8020 receiver. With a high probability it will work with other Onkyo receivers.
<table>
  <tr><td><b>Action</b></td><td><b>Command</b></td><td><b>Notes</b></td></tr>
  <tr><td>Input CD</td><td>0x20</td><td>Switch input to CD channel</td></tr>
  <tr><td>Turn On + CD</td><td>0x2F</td><td>Turn ON receiver and select CD as input channel</td></tr>
  <tr><td>Input TAPE</td><td>0x70</td><td>Switch input to TAPE channel</td></tr>
  <tr><td>Turn On + TAPE</td><td>0x7F</td><td>Turn ON receiver and select TAPE as input channel</td></tr>
  <tr><td>Input BD/DVD</td><td>0x120</td><td>Switch input to BD/DVD channel</td></tr>
  <tr><td>Turn On + BD/DVD</td><td>0x12F</td><td>Turn ON receiver and select BD/DVD as input channel</td></tr>
  <tr><td>Input DOCK</td><td>0x170</td><td>Switch input to DOCK channel</td></tr>
  <tr><td>Turn On + DOCK</td><td>0x17F</td><td>Turn ON receiver and select DOCK as input channel</td></tr>  
  <tr><td>Dimmer Hi</td><td>0x2B0</td><td>Set dimmer brightness to highest level</td></tr>
  <tr><td>Dimmer Mid</td><td>0x2B1</td><td>Set dimmer brightness to mid level</td></tr>  
  <tr><td>Dimmer Lo</td><td>0x2B2</td><td>Set dimmer brightness to lowest level</td></tr>  
  <tr><td>Dimmer Hi</td><td>0x2B8</td><td>Set dimmer brightness to highest level</td></tr>
  <tr><td>Dimmer Lo</td><td>0x2BF</td><td>Set dimmer brightness to lowest level</td></tr>    
  <tr><td>Turn Off</td><td>0x420</td><td>Turn OFF(set into standby) receiver</td></tr>  
  <tr><td>Test mode</td><td>0x421 - 0x424</td><td>Some kind of test modes. Leave test mode is possible by code 0x420 (Turn Off). Test modes provides clear of receiver setting.</td></tr>
  <tr><td>Radio search next</td><td>0x430</td><td>Tune next radio station when radio is selected.</td></tr>  
  <tr><td>Radio search previous</td><td>0x431</td><td>Tune previous radio station when radio is selected.</td></tr>  
  <tr><td>Radio Stereo/Mono</td><td>0x432</td><td>Switch between Stereo and Mono when FM radio is selected.</td></tr>  
  <tr><td>Radio station next</td><td>0x433</td><td>Jump to next stored radio station when radio is selected.</td></tr>  
  <tr><td>Radio station previous</td><td>0x434</td><td>Jump to previous stored radio station when radio is selected.</td></tr>
</table>

### TX-SR304 receiver
Thanks to lonejeeper 
<table>
  <tr><td><b>Action</b></td><td><b>Command</b></td><td><b>Notes</b></td></tr>
  <tr><td>Input CD</td><td>0x20</td><td>Switch input to CD channel</td></tr>
  <tr><td>Input TAPE</td><td>0x70</td><td>Switch input to TAPE channel</td></tr>
  <tr><td>Input BD/DVD</td><td>0x120</td><td>Switch input to BD/DVD channel</td></tr>
  <tr><td>Input HDD</td><td>0x170</td><td>Switch input to HDD channel</td></tr>
  <tr><td>Input Video2</td><td>0x1A0</td><td>Switch input to Video2 channel</td></tr>  
  <tr><td>Vol Up</td><td>0x1A2</td><td>Volume Up</td></tr>
  <tr><td>Vol Down</td><td>0x1A3</td><td>Volume Down</td></tr>
  <tr><td>Mute</td><td>0x1A4</td><td>Mute</td></tr>
  <tr><td>Power OFF</td><td>0x1AE</td><td>Power OFF</td></tr>
  <tr><td>Power ON</td><td>0x1AF</td><td>Power ON</td></tr>
  <tr><td>Dim</td><td>0x2B0</td><td>Set dimmer brightness to highest level</td></tr>
  <tr><td>Dimer</td><td>0x2B1</td><td>Set dimmer brightness to mid level</td></tr>  
  <tr><td>Dimmest</td><td>0x2B2</td><td>Set dimmer brightness to lowest level</td></tr>  
  <tr><td>Dimmer Daytime</td><td>0x2B8</td><td>Set daytime brightness</td></tr>
  <tr><td>Dimmer Nighttime</td><td>0x2BF</td><td>Set nighttime brightness</td></tr>    
  <tr><td>Test mode</td><td>0x421 - 0x423, 0x430</td><td>RDS TEST</td></tr>  
</table>

### TX-SR313 receiver 
Thanks to wongcz
<table>
  <tr><td><b>Action</b></td><td><b>Command</b></td><td><b>Notes</b></td></tr>
  <tr><td>Input Aux</td><td>0x20</td><td>Switch input to AUX channel</td></tr>
  <tr><td>Turn ON + AUX</td><td>0x2F</td><td>Turn ON receiver and select AUX as input channel</td></tr>
  <tr><td>Input TV(/CD)</td><td>0x70</td><td>Switch input to TV(/CD) channel</td></tr>
  <tr><td>Turn ON + input TV(/CD)</td><td>0x7F</td><td>Turn ON receiver and select TV(/CD) as input channel</td></tr>
  <tr><td>Input BD/DVD</td><td>0x120</td><td>Switch input to BD/DVD channel</td></tr>
  <tr><td>Turn ON + input BD/DVD</td><td>0x12F</td><td>Turn ON receiver and select BD/DVD as input channel</td></tr>
  <tr><td>Turn ON + input DOCK</td><td>0x17F</td><td>Turn ON receiver and select DOCK as input channel</td></tr>
  <tr><td>Dim</td><td>0x2B0</td><td>Set dimmer brightness to highest level</td></tr>
  <tr><td>Dimer</td><td>0x2B1</td><td>Set dimmer brightness to mid level</td></tr>  
  <tr><td>Dimmest</td><td>0x2B2</td><td>Set dimmer brightness to lowest level</td></tr>  
  <tr><td>Dimmer Daytime</td><td>0x2B8</td><td>Set daytime brightness</td></tr>
  <tr><td>Dimmer Nighttime</td><td>0x2BF</td><td>Set nighttime brightness</td></tr>    
  <tr><td>Test mode</td><td>0x421 - 0x423, 0x430</td><td>RDS TEST</td></tr>  
</table>

### TX-SR333 receiver 
Thanks to ogrady
<table>
  <tr><td><b>Action</b></td><td><b>Command</b></td><td><b>Notes</b></td></tr>
  <tr><td>Input TV/CD</td><td>0x20</td><td>Switch input to TV/CD channel</td></tr>
  <tr><td>Input BD/DVD</td><td>0x120</td><td>Switch input to BD/DVD channel</td></tr>  
  <tr><td>Dim</td><td>0x2B0</td><td>Set dimmer brightness to highest level</td></tr>
  <tr><td>Dimer</td><td>0x2B1</td><td>Set dimmer brightness to mid level</td></tr>  
  <tr><td>Dimmest</td><td>0x2B2</td><td>Set dimmer brightness to lowest level</td></tr>  
  <tr><td>Test mode set</td><td>0x421 - 0x424</td><td>Test 1-00,2-00,3-00,4-00</td></tr>  
  <tr><td>Test</td><td>0x425</td><td>Test x-01</td></tr>
  <tr><td>Test</td><td>0x426</td><td>Test x-02</td></tr>
  <tr><td>Test</td><td>0x427</td><td>WiFi test</td></tr>
  <tr><td>Test</td><td>0x428</td><td>Route test</td></tr>
  <tr><td>Test</td><td>0x42a</td><td>Key Test Mode</td></tr>
  <tr><td>Test</td><td>0x42b</td><td>Test x-07</td></tr>
  <tr><td>Test</td><td>0x42c</td><td>Test x-08</td></tr>
  <tr><td>Test</td><td>0x42d</td><td>Test x-09</td></tr>
  <tr><td>Test</td><td>0x42e</td><td>Test x-00</td></tr>
  <tr><td>Test mode set</td><td>0x43e</td><td>Test 5-00</td></tr>
  <tr><td>Test</td><td>0x43f</td><td>CEC test</td></tr>
</table>

### HT-R530 receiver

Thanks to John Wohlers.

The following RI commands were experimentally verified on an Onkyo
HT-R530 AV receiver using an ESP32-C3 SuperMini, BSS138 bidirectional
logic level shifter, 3.5 mm mono cable, and ESPHome's native Onkyo
RI transmitter.

| Action | Command | Notes |
| --- | --- | --- |
| Input CD | `0x020` | Selects CD |
| Input TAPE | `0x070` | Selects TAPE |
| Input DVD | `0x120` | Selects DVD |
| Input VIDEO 2 | `0x1A0` | Selects VIDEO 2 |
| Volume Up | `0x1A2` | VIDEO 2 only |
| Volume Down | `0x1A3` | VIDEO 2 only |
| Mute | `0x1A4` | VIDEO 2 only |
| Unmute | `0x1A5` | VIDEO 2 only |
| Power OFF | `0x1AE` | VIDEO 2 only |
| Power ON | `0x1AF` | VIDEO 2 only |

#### Testing notes

- Power, volume, and mute commands only responded when VIDEO 2
  was selected. They did not respond on the other tested inputs,
  including VIDEO 1 and VIDEO 3.
- Power cycling preserved the previously selected VIDEO 2 input.
- No absolute volume-setting command was identified.

#### Negative test results

The following experimental commands produced no observable response:

| Codes | Intended test |
| --- | --- |
| `0x022`, `0x023` | CD volume control |
| `0x024`, `0x025` | CD mute/unmute |
| `0x122`, `0x123` | DVD volume control |
| `0x124`, `0x125` | DVD mute/unmute |
| `0x190` | Possible VIDEO 1 selection |
| `0x1B0` | Possible VIDEO 3 selection |
| `0x170` | Alternate input selection |

Receive-only testing using ESPHome's Onkyo RI decoder and raw
signal logging did not capture any RI traffic during infrared
remote or front-panel operation. The receive circuit was not
independently validated, so this is not conclusive evidence that
the receiver does not transmit RI messages.

### HT-R340 receiver

Tested model: **Onkyo HT-R340**.

The HT-R340 shares several RI commands with the TX-SR304, but some commands are
accepted only while a particular input is selected. The following results were
verified experimentally through the receiver's RI jack.

<table>
<tr><th>Command</th><th>Code</th><th>Result on HT-R340</th></tr>
<tr><td>CD</td><td>0x020</td><td>Selects CD</td></tr>
<tr><td>TAPE</td><td>0x070</td><td>Selects TAPE</td></tr>
<tr><td>DVD</td><td>0x120</td><td>Selects DVD</td></tr>
<tr><td>VIDEO2</td><td>0x1A0</td><td>Selects VIDEO2</td></tr>
<tr><td>Power on + CD</td><td>0x02F</td><td>Verified</td></tr>
<tr><td>Power on + DVD</td><td>0x12F</td><td>Verified</td></tr>
<tr><td>Power on + VIDEO2</td><td>0x1AF</td><td>Verified</td></tr>
<tr><td>Volume up</td><td>0x1A2</td><td>Works only while VIDEO2 is selected</td></tr>
<tr><td>Volume down</td><td>0x1A3</td><td>Works only while VIDEO2 is selected</td></tr>
<tr><td>Power off</td><td>0x1AE</td><td>Works only while VIDEO2 is selected</td></tr>
</table>

Negative results and cautions:

* No working RI command for VIDEO1 has been found.
* `0x170` (HDD on some receivers) did not select VIDEO3; no working VIDEO3
  command has been found.
* `0x002` and `0x003` do not act as receiver-wide volume commands.
* The derived volume pairs `0x022`/`0x023`, `0x072`/`0x073`,
  `0x122`/`0x123`, and `0x172`/`0x173` did not control volume on their
  corresponding inputs.
* The derived standby commands `0x02E`, `0x07E`, `0x12E`, and `0x17E` did not
  switch the receiver off. Only `0x1AE`, with VIDEO2 selected, worked.
* Therefore, a working input-group prefix plus a known suffix must not be
  assumed to form a valid volume or standby command on this receiver.

Use a correctly wired 3.5 mm mono cable: tip is RI data and sleeve is ground.
Some TRS/TRRS cables do not mate correctly with the switched RI jack and can
make otherwise valid commands appear not to work. In the tested setup, one
three-contact 3.5 mm cable had ground on the ring (the middle contact), not on
the sleeve. Do not assume a cable's internal wiring; verify its contacts with a
multimeter before connecting it.

### TX-SR504 receiver
Thanks to eminent-noodles9 
<table>
  <tr><td><b>Action</b></td><td><b>Command</b></td><td><b>Notes</b></td></tr>
  <tr><td>Power On</td><td>0x1AF</td><td>Power ON (works with the input Video 2)</td></tr>
  <tr><td>Power Off</td><td>0x1AE</td><td>Power OFF (works with the input Video 2)</td></tr>
  <tr><td>Mute</td><td>0x1A4</td><td>Mute (works with the input Video 2)</td></tr>
  <tr><td>Unmute</td><td>0x1A5</td><td>Unmute (works with the input Video 2)</td></tr>
  <tr><td>Volume Up</td><td>0x1A2</td><td>Volume Up (works with the input Video 2)</td></tr>  
  <tr><td>Volume Down</td><td>0x1A3</td><td>Volume Down (works with the input Video 2)</td></tr>
</table>

### TX-SR600 receiver
Thanks to kelvinlaw 
<table>
  <tr><td><b>Action</b></td><td><b>Command</b></td><td><b>Notes</b></td></tr>
  <tr><td>Input CD</td><td>0x20</td><td>Switch input to CD channel</td></tr>
  <tr><td>Turn On + CD</td><td>0x2F</td><td>Turn ON receiver and select CD as input channel</td></tr>
  <tr><td>Input TAPE</td><td>0x70</td><td>Switch input to TAPE channel</td></tr>
  <tr><td>Turn On + TAPE</td><td>0x7F</td><td>Turn ON receiver and select TAPE as input channel</td></tr>  
  <tr><td>Input BD/DVD</td><td>0x120</td><td>Switch input to BD/DVD channel</td></tr>
  <tr><td>Turn On + BD/DVD</td><td>0x12F</td><td>Turn ON receiver and select BD/DVD as input channel</td></tr>
  <tr><td>Input Video3</td><td>0x1A0</td><td>Switch input to Video3 channel</td></tr>
  <tr><td>Turn On + Input Video3</td><td>0x1AF</td><td>Turn ON receiver and select Video3 as input channel</td></tr>
  <tr><td>Power Off</td><td>0x1AE</td><td>Power OFF (only works if you are currently in Video 3!!)</td></tr>
</table>

### TX-SR603 receiver 
Thanks to jimtng 
<table>
  <tr><td><b>Action</b></td><td><b>Command</b></td><td><b>Notes</b></td></tr>
  <tr><td>Input Video3</td><td>0x1A0</td><td>Switch input to Video3 channel</td></tr>
  <tr><td>Vol Up</td><td>0x1A2</td><td>Volume Up (only when input is set to Video 3)</td></tr>
  <tr><td>Vol Down</td><td>0x1A3</td><td>Volume Down (only when input is set to Video 3)</td></tr>
  <tr><td>Mute</td><td>0x1A4</td><td>Mute (only when input is set to Video 3)</td></tr>
  <tr><td>Unmute</td><td>0x1A5</td><td>Unmute (only when input is set to Video 3)</td></tr>
  <tr><td>Power Off</td><td>0x1AE</td><td>Power OFF (only works if you are currently in Video 3!!)</td></tr>
  <tr><td>Turn On + Input Video3</td><td>0x1AF</td><td>Turn ON receiver and select Video3 as input channel</td></tr>
</table>

### TX-SR606 receiver 
<table>
  <tr><td><b>Action</b></td><td><b>Command</b></td><td><b>Notes</b></td></tr>
  <tr><td>Input CD</td><td>0x20</td><td>Switch input to CD channel</td></tr>
  <tr><td>Turn On + CD</td><td>0x2F</td><td>Turn ON receiver and select CD as input channel</td></tr>
  <tr><td>Input TAPE</td><td>0x70</td><td>Switch input to TAPE channel</td></tr>
  <tr><td>Turn On + TAPE</td><td>0x7F</td><td>Turn ON receiver and select TAPE as input channel</td></tr>  
  <tr><td>Input DVD</td><td>0x120</td><td>Switch input to DVD channel</td></tr>
  <tr><td>Turn On + DVD</td><td>0x12F</td><td>Turn ON receiver and select DVD as input channel</td></tr>
  <tr><td>Input GAME/TV</td><td>0x1A0</td><td>Switch input to GAME/TV channel</td></tr>
  <tr><td>Vol Up</td><td>0x1A2</td><td>Volume Up (only when input is set to GAME/TV)</td></tr>
  <tr><td>Vol Down</td><td>0x1A3</td><td>Volume Down (only when input is set to GAME/TV)</td></tr>
  <tr><td>Mute</td><td>0x1A4</td><td>Mute (only when input is set to GAME/TV)</td></tr>
  <tr><td>Unmute</td><td>0x1A5</td><td>Unmute (only when input is set to GAME/TV)</td></tr>
  <tr><td>Power Off</td><td>0x1AE</td><td>Power OFF (only when input is set to GAME/TV)</td></tr>
  <tr><td>Turn On + GAME/TV</td><td>0x1AF</td><td>Turn ON receiver and select GAME/TV as input channel</td></tr>
  <tr><td>Setup</td><td>0x420-0x424</td><td>Displayed: SETUP. Playing loud noisy sounds</td></tr>
  <tr><td>CEC test</td><td>0x43E</td><td>Displayed: CEC TEST OK</td></tr>
  <tr><td>TEST 5-00</td><td>0x43F</td><td>Displayed: TEST 5-00</td></tr>
</table>
  
### A-803 receiver
<table>
  <tr><td><b>Action</b></td><td><b>Command</b></td><td><b>Notes</b></td></tr>
  <tr><td>Volume +</td><td>0x2</td><td>See notes on volume</td></tr>
  <tr><td>Volume -</td><td>0x3</td><td>See notes on volume</td></tr>
  <tr><td>Power On/Power Off</td><td>0x4</td><td>The receiver actually enters/exits standby since the only way to properly shut it down is through the power switch located on the front of the receiver itself.</td></tr>
  <tr><td>Mute</td><td>0x5</td><td></td></tr>
  <tr><td>Input Aux/Video</td><td>0x6</td><td></td></tr>
  <tr><td>Input Tape-2 Monitor</td><td>0x7</td><td></td></tr>
  <tr><td>Input Tape-1/DAT</td><td>0x8</td><td>Alternative code: 0x70.</td></tr>
  <tr><td>Input CD</td><td>0x9</td><td>Alternative code: 0x20.</td></tr>
  <tr><td>Input Phono</td><td>0xA</td><td>Alternative code: 0x30.</td></tr>
  <tr><td>Input Tuner</td><td>0xB</td><td>Alternative code: 0xE0.</td></tr>
  <tr><td>Source direct</td><td>0x13</td><td></td></tr>
  <tr><td>OFF</td><td>0xEA</td><td>This code will switch the receiver into stanby mode, but it will not switch it back on.</td></tr>
</table>

### A-9050 receiver
Thanks to Aaron G
<table>
  <tr><td><b>Action</b></td><td><b>Command</b></td><td><b>Notes</b></td></tr>
  <tr><td>Vol Up</td><td>0x2</td><td>Volume Up</td></tr>
  <tr><td>Vol Down</td><td>0x3</td><td>Volume Down</td></tr>
  <tr><td>Turn ON/OFF</td><td>0x4</td><td>Turn receiver ON and OFF</td></tr>
  <tr><td>Mute/Unmute</td><td>0x5</td><td>Toggle Mute</td></tr>
  <tr><td>Input Line 1</td><td>0x20</td><td>Select Line 1 as input channel</td></tr>
  <tr><td>Turn ON + Input Line 1</td><td>0x2F</td><td>Turn ON and select Line 1 as input channel</td></tr>
  <tr><td>Input Next</td><td>0xD5</td><td>Select next input channel</td></tr>
  <tr><td>Input Prev</td><td>0xD6</td><td>Select previous input channel</td></tr>
  <tr><td>Mute</td><td>0xD7</td><td>Mute</td></tr>
  <tr><td>Unmute</td><td>0xD8</td><td>Unmute</td></tr>
  <tr><td>Turn ON</td><td>0xD9</td><td>Turn ON</td></tr>
  <tr><td>Turn OFF</td><td>0xDA</td><td>Turn OFF</td></tr>
  <tr><td>Input Line 2</td><td>0xE0</td><td>Select Line 2 as input channel</td></tr>
  <tr><td>Turn ON + Input Line 2</td><td>0xFB</td><td>Turn ON and select Line 2 as input channel</td></tr>
  <tr><td>Input Line 3</td><td>0x170</td><td>Select Line 3 as input channel</td></tr>
  <tr><td>Turn ON + Input Line 3</td><td>0x17F</td><td>Turn ON and select Line 3 as input channel</td></tr>
  <tr><td>Test</td><td>0x421</td><td>Test Mode?</td></tr>
  <tr><td>Test</td><td>0x422</td><td>Test Mode?</td></tr>
  <tr><td>Test</td><td>0x423</td><td>Test Mode?</td></tr>
</table>

#### Notes on volume
Volume control codes shown in the table are sent by the receiver out of its RI ports when adjusting the volume using a remote control (they can be found using an oscilloscope).
However, the receiver will not react to these codes when they are sent from an external device, effectively making impossible to control its volume through RI signals.

### Onkyo ND-S1

Thanks to asitwouldseem

Onkyo ND-S1 is iPod dock and external audio interface for PCs of the era.

<table>
  <tr><td><b>Action</b></td><td><b>Command</b></td><td><b>Notes</b></td></tr>
  <tr><td>Play</td><td>0x520</td><td></td></tr>
  <tr><td>Pause</td><td>0x521</td><td></td></tr>
  <tr><td>PC Mode</td><td>0x591</td><td></td></tr>
  <tr><td>iPod Mode</td><td>0x594</td><td></td></tr>
  <tr><td>Power Off</td><td>0x5C5</td><td></td></tr>
  <tr><td>Menu</td><td>0x5D6</td><td></td></tr>
  <tr><td>Centre Button</td><td>0x5D7</td><td></td></tr>
  <tr><td>Skip Forwards</td><td>0x5C0</td><td></td></tr>
  <tr><td>Skip Backwards</td><td>0x5C1</td><td></td></tr>
  <tr><td>Power Toggle</td><td>0x5C4</td><td></td></tr>
  <tr><td>Stop</td><td>0x5C7</td><td></td></tr>  
</table>

## Test program
Program is located in repo folder Onkyo_test. It serves for check all codes (0x0 - 0xFFF) on target device in 500ms interval. For data line pin 10 is used as default. 

Actual checked code is sent as ASCII through serial port and can be displayed in terminal. For serial port 9600b/s is set.  Using terminal test program can be stopped, reset or user defined code could be used. 

Terminal commands:
* p - pause/run command sending
* r - reset loop (program start from 0)
* hexadecimal number - number in hexadecimal format represents code that user want to test on target device. From this code automatical procedure will continue.
