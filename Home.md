Welcome to the Renault-BT wiki!

# Architecture
The purpose of the _RenaultBT module_ is to provide the possibility for the users to play audio via Bluetooth (using the A2DP profile) from such devices (_audio sources_) which support that, using the built-in head unit in the car as an amplifier. In the followings the architecture of the _RenaultBT module_ will be described in details.

## Basics
The built-in head unit (HU) is only extendable by a CD Changer unit (CDC), which can be connected to the head unit as a controllable external audio source. The head unit is able to play audio from the connected CDC unit and also able to control it. The CD Changer is connected to the head unit using two interfaces: the _ICDChanger_ interface is used by the head unit to retrieve information (e.g. available CDs, current track, current position in track, etc.) and to control the device (e.g. change CD, select track, play, pause, etc.). On the other hand, the head unit provides the _S/PDIF_ interface, which is used by the CD Changer to transmit digital audio to it. When the CD Changer is selected as an audio source, the head unit acts as a control interface for that and an amplifier for the received audio (including D/A conversation as well).<br/>
![HU_CDC](https://github.com/lengyela89/Renault-BT/blob/master/Docs/HU_CDC.svg)<br/>

## The ReanultBT module
Since the built-in head unit is only able to use a CD Changer as an external audio source, the basic idea behind this project is to create a module which can act as a CDC unit and which is able to transmit audio using the S/PDIF interface from an A2DP capable bluetooth device to the head unit. In the followings the main components of the RenaultBT module will be described in details with the used interfaces for the communication with the HU or for the audio transmission. The architecture of the whole system is depicted on the diagram below including the main internal components of the module.<br/><br/>
The system consists of three main components: the **_head unit_**, the **_audio source_** and the **_RenaultBT module_**. In this configuration, the _head unit_ is used as a control interface for the CDC unit and it also used as a D/A converter and amplifier for the received audio signal. The _RenaultBT_ module acts as a CD Changer unit towards the head unit: it provides the retrieved information, accepts the command requests and transmits audio from the _audio source_ to the _head unit_. So that, from the HU's point of view, the _RenaultBT_ module behaves as if it were a CDC unit, but it transmits audio from a bluetooth device (using the A2DP profile) to the _head unit_ on the _S/PDIF_ interface.

![Architecture](https://github.com/lengyela89/Renault-BT/blob/master/Docs/Components.svg)<br/>
The _RenaultBT_ module consists of the following main components (as it is also depicted on the diagram above with used interfaces between them):
* Controller (STM32F103),
* Bluetooth module (CSRA64215),
* Audio module (WM8804).

Based on their responsibilities, these components can be organized into two groups: on one hand, they must emulate the CD Changer unit, while on the other hand they must transmit audio from a bluetooth _audio source_ to the head unit on the _S/PDIF_ interface. As it can be seen on the diagram, the _ICDChanger_ interface is provided by the _Controller_ module, thus it does the CDC emulation towards the _head unit_ (details can be found [here](#CDC-emulation)) which also includes the accepting and processing of control commands (next/previous track, play/pause, etc.) received from the HU. Besides these, it is also responsible for the initial configuration of the _AudioModule_ on startup using the _IAMConfiguration_ interface. The _BTModule_ and _AudioModule_ is responsible for the audio transmission between the audio source (A2DP capable bluetooth device) and the _head unit_. The _BTModule_ receives audio from the connected bluetooth device and provides it on its _I2S_ output interface to the _AudioModule_. The _AudioModule_ converts the incoming audio stream and provides it on its _S/PDIF_ output interface towards the head unit. The details on the audio transmission and the configuration of the _BTModule_ and _AudioModule_ can be found [here](#Audio-transmission).<br/><br/>

# CDC emulation
_Used sources: [TLCDCEmu project](http://tlcdcemu.sourceforge.net/protocol.html), [MeganeBT Project](https://github.com/Tomasz-Mankowski/MeganeBT)_
## Hardware interface
On hardware level, the head-unit and the Renault-BT module (CDC emulator) are connected to each other using UART. In case of the head unit, logic one is signaled by about 1V, while logic zero is signaled by about 12V on the Rx/Tx pins of the head unit. These signals are transformed by the _HU_CDC_InterfaceAdapter_ hardware component to be connectable to the controller's UART interface according to the following:
- logic zero (from the head unit) is signaled by about 0V to the controller;
- logic one (from the head unit) is signaled by about 3V3 to the controller;
- logic zero (from the controller) is signaled by about 12V to the head-unit;
- logic one (from the controller) is signaled by about 0V to the head-unit. <br/>

Details of the transmission:
- baud rate: 9600 bps
- word length: 8 bits
- parity: even
- stop bits: 1 bit <br/>

Circuit diagram:<br/>
![HU_CDC_InterfaceAdapter](https://github.com/lengyela89/Renault-BT/blob/master/Schematics/export/HU_CDC_InterfaceAdapter-HU_CDC_InterfaceAdapter.svg)

## Software interface (communication protocol)
This chapter describes the communication protocol between the head-unit and the _RenaultBT_ module. Basically, there are two types
 of messages which are used during the communication: the _fragment (FRG)_ and the _acknowledgement (ACK)_ (the structure of these messages is described
 [here](http://tlcdcemu.sourceforge.net/protocol.html) in more details). The basic rules of the communication are the followings:

- the ID of a _fragment_ must be
  - zero (0), if it is the first sent fragment
  - the ID of the last sent _fragment_ increased by one (except in case of _fast retry_, see below)
  - zero (0), if the ID of the last sent fragment is 255 (the ID field is 1 byte long and must wrap around when it reaches its maximal value)
- if a _fragment_ is received, an _ACK_ must be sent within 50ms
- if a _fragment_ cannot be sent from the _RenaultBT_ module because of some low-level communication error, or an _ACK_ is not received within 50ms,
 the same fragment (with the same ID) must be resent immediately (at most 2 more times) - this is the so-called _fast retry_
- if the _fast retry_ cannot solve the problem, the fragment must be resent after 1000ms with an increased ID (at most 2 more times) - this is
 the so-called _periodic retry_
- if the _periodic retry_ cannot solve the problem, it is handled as a _communication error_.

From the perspective of the communication, the _CDC Emulation_ can be divided into the following main parts: _booting_, _standby_ and _playing_. The following diagram depicts the main states of the _emulator_ and the transitions between them using a simplified state-machine diagram. As it can be seen, the _emulator_ has the following main states: _NotConfigured_, _Configured_, _Booting_, _Standby_, _Playing_ and _Error_. From these, the _NotConfigured_ and _Configured_ states are used to indicate whether the _emulator_ is ready to start (all the used hardware interfaces are configured successfully) or not, thus these are not relevant in terms of the communication.

![CDCEmulator_SM_Simplified](https://github.com/lengyela89/Renault-BT/blob/master/Docs/CDCEmulation_SwInterface-CDCEmulator_SM.svg)

The _Booting_ composite state is used to indicate that the emulator is doing its booting process. The diagram below depicts the exact sequence of the messages between the HU and the CDC Emulator during the booting process. At the end of this sequence if a _HU_ON_MSG_ is received within the defined timeout (currently it is 2 secs) from the HU, the booting is finished successfully and the emulator switches to the next state (_Standby_); otherwise, in case of timeout or any permanent communication error during the process the emulator switches to _Error_ state.

![CDCEmulator_Booting_SEQ](https://github.com/lengyela89/Renault-BT/blob/master/Docs/CDCEmulation_SwInterface-Booting_SEQ.svg)

In the _Standby_ state the system does not play any audio, it only sends status messages (_STATUS_MSG_) in every second to the HU and _CD summary message_ (_CD_SUMMARY_MSG_) if it's requested by the HU. The _status message_ is used to give information about the current state of the CD (e.g. ready, paused, playing, etc.) and the tray (e.g. loading, ready, unloading, etc.) and about the selected CD. The _CD summary message_ is used to give information for the head-unit about the currently selected CD (e.g. total number of tracks, total running time). As it can be seen, this state is used in those cases when the booting process is finished successfully and playing has not been started yet or playing has already been started but it is paused (_PAUSE_MSG_) or stopped (_STOP_PLAY_MSG_). The _emulator_ switches from _Standby_ to _Playing_ state only, if it receives the _start play_ message (_START_PLAY_MSG_) from the head-unit. In case of any permanent communication error in _Standby_ state the emulator switches to _Error_ state.

![CDCEmulator_Standby_SM](https://github.com/lengyela89/Renault-BT/blob/master/Docs/CDCEmulation_SwInterface-Standby_SM.svg)
 
The _Playing_ state indicates that the _RenaultBt module_ is currently playing audio to the head-unit. In this state, a _playing_ message (_PLAYING_MSG_) is sent to the head-unit in every second, which is used to inform the head-unit about the current position of the playing (e.g. track number, total running time of the CD, position within the current track HH:MM:SS, etc.). From this state, the _emulator_ can switch to _Standby_ state if it receives a _stop play_ (_STOP_PLAY_MSG_) or _pause_ (_PAUSE_MSG_) message from the HU. In case of any permanent communication error in _Playing_ state the emulator switches to _Error_ state.

![CDCEmulator_Playing_SM](https://github.com/lengyela89/Renault-BT/blob/master/Docs/CDCEmulation_SwInterface-Playing_SM.svg)

The _Error_ state is used to indicate that some error occurred during the operation that cannot be handled and thus the _emulator_ is not able to work as it's expected. As it is described earlier, the _emulator_ switches to _Error_ state in case of timeout during the booting process, or in case of any permanent communication error during its operation (independently from its current state). After the _emulator_ switches to the _Error_ state, it completely stops working (it does not send and receive messages anymore in the current power cycle), and the _error indicator (see [Error handling chapter](#Error-handling))_ is switched on. While the _emulator_ is in _Error_ state, only the last state (before the _Error_) can be read out from the module (currently no detailed error-frame is saved).

### Used messages
|Name|ID|Description|Values|
|----|--|-----------|------|
| Booting | BOOTING_MSG | Used to indicate that the booting process has been started on the CDC/Emulator. | (0x60 0x06) |
| Boot OK| BOOTING_OK_MSG | Used to indicate that the booting process finished successfully. | (0x00 0x25) |
| Tray status | TRAY_STATUS_MSG | Used to inform the HU about the current state of the tray. | CD state: PLAYING, CD number: 01, CD bitmap: 0xFCh (6/6 CDs are present) |
| Random status| RANDOM_STATUS_MSG | Used to inform the HU about the _random status_. | Random is OFF. |
| Status message | STATUS_MSG | Used to give information about the current state of the CD (e.g. ready, paused, playing, etc.) and the tray (e.g. loading, ready, unloading, etc.) and the selected CD | CD state: NO_CD_LOADED, Tray state: CD_READY, CD number: 01|
| CD summary | CD_SUMMARY_MSG | Used to give information for the head-unit on the currently selected CD (e.g. total number of tracks, total running time) | Total number of Tracks on CD: 16, Total Running Time of CD (HH:MM:SS): 01:00:00 |
| Playing | PLAYING_MSG | Used to inform the head-unit about the current position of the playing | Track number: 01, CD Time (hour): 01, CD Time (minutes): 00, CD Time (second): 00, CD Time sector: 00, Track Time (hour): 00, Track Time (minute): 00, Track Time (second): 00, CD Time sector: 00 |
| | | | |
| Head-unit ON | HU_ON_MSG | Sent by the HU to acknowledge that the booting process finished successfully. | (0x93h) |
| Request CD info | REQUEST_CD_INFO_MSG | Sent by the HU to request information about the currently selected CD. | (0x86h) |
| Start play | START_PLAY_MSG | Sent by the HU to request the CDC/emulator to start playing the currently selected CD. | (0x13h) |
| Stop play | STOP_PLAY_MSG | Sent by the HU to request the CDC/emulator to stop playing. | (0x19h) |
| Pause | PAUSE_MSG | Sent by the HU to request the CDC/emulator to pause playing. | (0x1Ch) |

# Audio transmission
TODO: the description of the audio transmission goes here
TODO: describing how the audio is transmitted between BTmodule and WM8804 including the settings (diagrams for the data transmission can be used from WM8804 datasheet)<br/>
The following simplified component diagram depicts how the audio is transmitted from the audio source to the head-unit. The audio source can be any [A2DP](https://en.wikipedia.org/wiki/List_of_Bluetooth_profiles#Advanced_Audio_Distribution_Profile_(A2DP))-capable device (e.g. a mobile or smart device), which means that it is able to stream audio to a receiver unit (in this case to the _RenaultBT module_) via bluetooth. The responsibility of the _RenaultBT module_ (regarding the audio) is to transmit the received stream from the source to the head-unit on its [S/PDIF](https://en.wikipedia.org/wiki/S/PDIF) output. When on the head-unit the _CDChanger (which is emulated by the RenaultBT module)_ is selected as the current audio source, it does the D/A conversion and amplifies the received signal.
![Audio transmission](https://github.com/lengyela89/Renault-BT/blob/master/Docs/Components-Audio.svg)<br/>
Within the _RenaultBT module_, the audio stream transmission is realized by two components: the _BTModule (CSRA64215)_ is responsible for handling the bluetooth communication (audio stream, commands, etc.) and for transmitting the received stream on [I2S](https://en.wikipedia.org/wiki/I%C2%B2S) interface to the _AudioModule (WM8804)_. The _AudioModule_ is responsible for transmitting the received audio stream from its _I2S_ interface to its _S/PDIF_ interface towards the head-unit. Both of them need to be configured properly in order to be able to communicate with each other on the _I2S_ interface.

## Hardware interface
### _BTModule (CSRA64215)_
#### Audio transmission on _I2S_ interface
In the _BTModule_ the _SPIPCM, CLK, CSB, MOSI and MISO ports_ are shared between the _I2S_ and the _SPI_ interfaces. In order to use them for the _I2S_ communication, the _SPIPCM_ port must be connected to the ground. In this case, the _I2S_ interface is realized by the following ports:
 * _CLK:_ continuous serial clock (_SCK_), or also knows as bit clock (_BCLK_). It is used to indicate when a bit of data on the _SD_ port is ready to be read (triggers the read for example on rising edge).
 * _CSB:_ word select (_WS_), or also known as left-right clock (_LRCLK_) or frame sync (_FS_). Used to indicate whether the left (low level) or the right (high level) channel is sent currently. 
 * _MISO:_ serial data (_SD_). The PCM-encoded audio stream (left and right channel's sample alternately).

Since the _BTModule_ operates on 1.8 volts, while the _AudioModule (WM8804)_ expects at least (0.7 * DVDD) volts for high input values (in this case at least 0.7*3.3 = 2.31V), the _I2S_ output of the _BTModule_ must be translated to 3V3 voltage level. This translation is done by the _GTL2003 module_ on the _CLK, CSB and MISO output ports_ (the reference voltage for these signals are provided by the module on port _1V8_). The translated signals (_I2S_CLK, I2S_WS and I2S_SD_OUT_) are directly connected to the _AudioModule's I2S input ports_. <br/>

Circuit diagram:<br/>
![HU_CDC_InterfaceAdapter](https://github.com/lengyela89/Renault-BT/blob/master/Schematics/export/BTModule-BTModule.svg)

#### Configuration on _SPI_ interface
The _BTModule_ can be configured using the _SPI_ interface, which is mapped to the _CLK, CSB, MOSI and MISO ports_. In order to use them for the _SPI_ communication, the _SPIPCM_ port must be pulled high (to 1.8 volts). For the module to be reconfigurable, the _SPIPCM, CLK, CSB and MISO ports_ are only connected by jumpers to the board, thus they can be easily disconnected and used for the _SPI_ configuration.

USB SPI programmer and debugger for CSR BlueCore bluetooth chips can be found [here](https://github.com/lorf/csr-spi-ftdi) (DIY, based on FTDI FT232R USB to UART converter chip).

### _AudioModule (WM8804)_
#### Audio transmission to the head-unit on _S/PDIF_ interface
The goal of the _AudioModule_ is to convert and transmit the incoming audio stream from its _I2S_ interface to its _S/PDIF_ interface towards the head-unit. The following ports are used for the _I2S_ communication:
 * _BCLK:_ continuous serial clock (_SCK_).
 * _LRCLK:_ word select (_WS_).
 * _DIN:_ serial data (_SD_).

Circuit diagrams:<br/>
![HU_CDC_InterfaceAdapter](https://github.com/lengyela89/Renault-BT/blob/master/Schematics/export/I2SToSPDIF-I2SToSPDIF.svg)<br/>

The output of the module is on its _TX0_ port. The TTL level output signal is converted to standard _S/PDIF_ coax cable output signal (~0.6Vpp) supported by the _74HC04_ buffer (this way the load is on the buffer instead of the _WM8804_). <br/>
![HU_CDC_InterfaceAdapter](https://github.com/lengyela89/Renault-BT/blob/master/Schematics/export/SPDIFOutput_buffered-I2SToSPDIF-SPDIFOutput_buffered.svg)

#### Configuration on _I2C_ interface
TODO: Configuration process (sequence diagram)

## Configuration of WM8804
The configuration of WM8804 module is done during the startup of the system by the _Controller_ module via I2C interface. The following changes are made on the default settings:
* Configuration of the clocks:
  * MCLK: 6.144MHz (Master clock input/output)
  * CLKOUT: 3.072MHz (High drive clock output at 64fs, 128fs, 256fs and 512fs)
  * LRCLK: 48kHz (Audio interface left/right word clock)
  * BCLK: 3.072MHz (128fs mode, BCLK=MCLK/2; Audio interface bit clock)
* Audio settings
  * Audio is received via Digital Audio Interface (I2S)
  * Audio is transmitted via S/PDIF
  * I2S settings:
    * Master mode (LRCLK, BCLK is generated by WM8804)
    * Invert LRCK polarity
    * BCLK not inverted
    * 20 bits per sample
    * Left justified mode

## Configuration of CSRA64215
The configuration files can be found here: [CSRA64215 configuration files](https://github.com/lengyela89/Renault-BT/tree/master/Configs). Modifications on the original configuration:
* Device was renamed to RENAULT-BT
* Audio settings:
  * Audio output routing: I2S
  * Audio HW for I2S output: PCM Block 1
  * I2S settings:
    * Slave operation
    * Left justified
    * No delay
    * 20 bits per sample
    * Music resampling frequency: 48kHz
  * Audio input routing: internal
  * A2DP volume level: HFP 15 
  * A2DP streaming is enabled
  * Codecs: AAC, aptX, aptX low latency
* Others:
  * AVRCP: Enabled
  * HFP 1.6: Disabled
  * HSP: Enabled
  * Party mode: OFF
  * Low battery tone: Disabled

# Error handling
When a permanent error is detected during the operation of the _RenaultBT module_ in any of its sub-modules, the system switches to an _Error_ state and inform the user about the event. The current version of the module indicates that an error occurred with a blinking led on the board (currently the speed of the blinking is the same for all kind of errors, thus the exact origin or the error cannot be determined based on this indicator). For more information about the internal errors of the sub-modules, see the corresponding documentation!