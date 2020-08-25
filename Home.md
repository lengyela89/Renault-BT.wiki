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

Schematic:<br/>
![HU_CDC_InterfaceAdapter](https://github.com/lengyela89/Renault-BT/blob/master/Schematics/export/HU_CDC_InterfaceAdapter-HU_CDC_InterfaceAdapter.svg)

## Software interface (communication protocol)
TODO: the description of the protocol goes here

# Audio transmission
TODO: the description of the audio transmission goes here
TODO: describing how the audio is transmitted between BTmodule and WM8804 including the settings (diagrams for the data transmission can be used from WM8804 datasheet)<br/>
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