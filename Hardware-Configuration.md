Hardware Configuration Reference
================================
Configuration options of the hardware aspects of Atrium are defined in
`hwcfg.wfc`. This file is used to generate C++ sources for storing the
configuration in the non-volatile memory (NVM), and to provide on-line and
off-line mechanisms to view and modify the configuration. Use of these tools
is explained in the top level `README` file.

This document describes the configuration options detail, and also gives an
insight into what is described in the `hwcfg.wfc` and how to make use of it.

Configuration Hierarchy
=======================
The configuration is clustered into a hierarchy different topics. The top
level configuration class is defined by the `message HardwareConfig`. Some
elements of this configuration are prefixed by the keyword `repated` which
means that there can be multiple of this configuration, which can be accessed
via their index in square brackets.

The relevant command for adding an element to a repeated field are:
- on the console: `hwconf add <fieldname>`
- using `atriumcfg`: `add <fieldname>`

Setting individual values of fields, is done by:
- on the console: `hwconf set <group>.<filed> <value>`
- using `atriumcfg`: `hwconf set <group>.<filed> <value>`

The elements of the top-level configuration are:
- `fixed32 magic`: this magic value is used to identify binary files. This should always have value `0xAE54EDCB` for hardware configuration binaries.
- `SystemConfig system`: this can be used to store information about the system hardware itself and includes configuration options for console and USB. More on this below.
- `repeated UartConfig uart`: includes fields to set and define a logical UART `port` consisting of specific GPIOs for UART hardware channels (TX/RX), as well as control lines (CTS/RTS).
- `AdcConfig adc`: see below
- `TouchpadConfig touchpad` and `repeated TouchChannelConfig tp\_channel`: should be configured together. See below for details.
- `repeated GpioConfig gpios`: generic GPIO support. For details see below.
- `repeated SpiBusConfig spibus`: SPI support. For details see below.
- `repeated ButtonConfig button`: buttons support. For details see below.
- `repeated RelayConfig relay`: relays support. For details see below.
- `repeated LedConfig led`: LED support. For details see below.
- `BuzzerConfig buzzer`: buzzer support. For details see below.
- `Max7219Config max7219`: directly attached displays using MAX7219. See below.
- `repeated Ws2812bConfig ws2812b`: WS2812b color LED support. For details see below.
- `DhtConfig dht`: don't use these devices. See below.
- `repeated I2CConfig i2c`: I2C bus support. For details see below.
- `OneWireConfig onewire`: 1-wire bus support. For details see below.
- `repeated GpioCluster iocluster`: I/O extender support. For details see below.
- `DisplayConfig display`: display support. For details see below.

`SystemConfig system`
---------------------
The fields `manufacturer`, `board\_name`, `board\_rev`, `model\_name`, and
`model\_number` are purely for documentation purposes. I.e. you can set these
values to be able to remotely identify the hardware.

`diag\_uart` is the UART tx port that the diagnostic messages should be written
to. Set it to -1 to suppress diagnostics output on UART.

`console\_rx` and `console\_tx` set the UART rx and tx channels that should be used for the system UART console.

Equivalently, `usb\_con` is to enable (default) or disable the console on the
USB port, and `usb\_diag` to enable or suppress diagnostics on the USB port.

The `cc1\_gpio` and `cc2\_gpio` define on which ADC capable GPIO ports the CC1
and CC2 line of a USB-C connector are attached. If you set these fields, you
can find the status of the USB connector in the `env` variables. The variable
`cable` will be either `disconnected`, `connected` or `flipped`. Furthermore,
`Imax` will be set to the maximum allowed current based on the voltage levels
seen on the CC lines. I.e. there is currently no CC line protocol
implementation that would allow a handshake for higher requesting high
voltages.

`AdcConfig adc`
---------------
ADC configuration is a bit different for the ESP8266 family and the ESP32
family of devices.

For the ESP8266, you should set the name, and the number of bits of adc1. Adc2
should not be used on ESP8266, as it is also used for WiFi stuff.

The ESP32 family has a multiplexer with multiple channels that can be
configured individually. Before that you should also specify the number of bits
the sampling should be performed with.

After set configure the channels and ADC unit one by one. Every channel needs a
name that will be used in the `env` to show the sampled values.

If you set an interval in ms then sampling will occur automatically every
interval ms. The result can be either updated directly or calculated of a
window of x samples that can be set with the window field.

Finally, you can add a translation of the ADC into its related physical
measurement value, by setting `scale`, `offset`, and `dim` for the associated
dimension. `dim` is just for your convenience and will be shown as a suffix in
the `env` after the calculated value. E.g. 25 centigrade.

`TouchpadConfig touchpad`
-------------------------
TODO

`repeated TouchChannelConfig tp\_channel`
-----------------------------------------
TODO

`repeated GpioConfig gpios`
---------------------------
Every GPIO needs a `name` that will be used for defining associated actions and
events. Additionally, you must specify, which GPIO port this name should be
associated with. The GPIO port is not limited to the internal one, but can also
be an external one that is addressable via a natively supported GPIO extender.
Finally, you need to set how to configure this GPIO port. Therefore, several
bits can be set in the configuration field:

	- bit 1,0: gpio\_mode\_t: input, output, output\_od
	- bit 4..2: gpio\_int\_type\_t
		{0=none, 1=pos edge, 2=neg edge, 3=both edges}
		{4=lolevel, 5=hilevel}: currently unused
	- bit 5: set initial level
	- bit 6: init level
	- bit 7: pull-up enable
	- bit 8: pull-down enable


`repeated SpiBusConfig spibus`
------------------------------
This configures one of the available SPI bus for using drivers of devices
attached to this bus. Take care to make sure to choose an available host. Host
0 does not exist, so the first host is number 1, which is defined as
SPI1\_HOST in the C headers.

Next, you need to define which GPIOs shall be used as MOSI, MISO, SCLK, and
optionally `wp` and `hold`. If you want to enable DMA, you must also set the
appropriate DMA channels for this. The `options` field is used to provided
further SPI specific options:

	- `txlsbfirst`: transmit LSB first
	- `rxlsbfirst` : receive LSB first
	- `mosi\_as\_miso` : if set 3-wire mode is enabled; i.e. MOSI is also used as MiSO
	- `positive\_cs` : inverts the regular CS logic to CS as high
	- `full\_duplex`: enable full duplex mode - i.e. receive while transmitting
	- `pol\_hi` : set polarity to high
	- `pha\_hi` : set phase to high

The devices on the bus can be configured individually in `repeated
SpiDeviceConfig devices`. It is necessary to set the driver `drv` to the
relevant device driver id and to set the GPIO of the CS line. The GPIOs for CD
(command/data line of some displays), interrupt, and reset lines are optional,
as well as setting the bus frequency in kHz.

`repeated ButtonConfig button`
------------------------------
Every button needs a name that will be used for creating the associated events.
Furthermore, you need to specify the GPIO port, which can also be a port on a
supported port-extender. Next, you must set the level of the relevant GPIO,
when the button is pressed.

If you attach a rotary encoder, you can also use this driver and set the `clk`
and `dt` GPIOs. Like this you will get additional events that signal the
turning of the encoder to the left or right.

`repeated RelayConfig relay`
----------------------------
Every relay needs a name that will be used for creating the associated actions.
Forthermore, you need to specify the GPIO port, which can also be a port on a
supported port-extender.

As relays should be operated at a limited frequency, you can also specify a
minimum time interval in ms using `min\\_itv` that will be used to block further
actions for that time interval after executing an action. After the time
interval, the next action will be accepted and executed. This can make sure
that a sequence of actions with low latency in between (i.e. high frequency)
will not destroy the relay.

Additionally, following bits can be set in the `options` field:
	- `active\_high`: set if the relay is attached active high.
	- `init\_on`: set if you want to initialize the relay to on while booting.
	- `persistent`: set if you want to keep the relay state persistent across boots. Fully persistence needs hardware support that is not available on all controllers. Devices that do not support it, may toggle the relay quickly while booting.
	- `opendrain`: if you need to configure the GPIO port as open-drain, then set this flag.
	- `mqtt` : if you want the relay to directly listen on MQTT request, set this bit.

`repeated LedConfig led`
-----------------------
Every relay needs a name that will be used for creating the associated actions.
Furthermore, you need to specify the GPIO port, which can also be a port on a
supported port-extender, unless you want to configure the LED for PWM dimming.

For PWM dimming, you can set the PWM channel using the `pwm\_ch` field. 

LEDs configured with `pwm\_ch` defined, will be listed and operated in the
`dim` command, and the ones without `pwm\_ch` set will be in the `led` command.

Additionally, following bits can be set in the `config` field:
	- `active\_high` : set this bit if the LED is attached active high.
	- `open\_drain` : set this bit if the port should be initialized as open drain.
	- `init\_high` : set this bit if you want to init the LED with high level.

LEDs that are not configured for PWM, can execute specific LED behaviors. Valid
behaviors are: off, on, seldom, often, inverted often, inverted seldom,
heartbeat, blink slow, blink medium, blink fast, blink very fast, blink once,
blink twice. These behaviors can be triggered using the action `led!set`
followed by the name of the LED and the behavior you want to see, separated by
a colon. E.g. `action led!set status:twice`.

Finally, if the name is set to `status`, the LED will exhibit the WiFi status.
If the name is set to `busy`, the LED will light up when the Atrium software is
busy executing events or timed actions. The busy-LED will not be listed in the
LED command.

`BuzzerConfig buzzer`
---------------------
This can be used to configure a buzzer that is attached to a single GPIO.
Beside setting the GPIO port, you can also add melodies (i.e. sequences of
frequency and time sets) with a name that can be played with the action
`buzzer!play`.

The melody needs a name to reference it for playing, and the field `repeated
fixed16 tones` is a sequence consisting of a 16bit frequency in Hz and a 16bit
time in ms. I.e. the even values are the frequencies, and the odd values are
the times.

For operating a buzzer the last available PWM channel will be used.

`Max7219Config max7219`
-----------------------
This section is specifically for configuring a MAX2719 that is directly
attached to the micro-controller.

Set the CS, CLK, and DOUT GPIOs as well as the number of 7-segment LEDs that
are driven by the device. If the ports must be set to open drain, this can be
enforced with the `odrain` field.

`Tlc5947Config tlc5947`
-----------------------
TODO - support currently limited.

`repeated Ws2812bConfig ws2812b`
--------------------------------
The WS2812b family of devices are RGB color LEDs that are attached with a timed
protocol for setting the RGB values. Therefore, you need to set the GPIO and a
name for the associated actions.

On the ESP32 family of devices you can also specify an RMT channel that should
be used to offload the time sensitive execution to the dedicated RMT hardware.
On ESP8266 the execution must be performed by the CPU directly.

Finally, you must specify the number of LEDs on this bus (`nleds`).

As this is a repeated field, multiple busses are supported.

`DhtConfig dht`
---------------
The fields of this configuration are just the GPIO and the model variant, which
can be RHT01, DHT11, DHT21, DHT22, AM2301, AM2302.

Use of DHT is strongly discouraged because of lack of accuracy and robustness
of these devices.

`repeated I2CConfig i2c`
------------------------
To use an I2C bus, you need to specify on which GPIOs SDA and SCL are attached.
Furthermore, you should specify the frequency in Hz that the bus should be
using. If you have external pull-ups for the I2C lines, set the `xpullup` flag
to true - otherwise the internal ones will be enabled.

Some I2C devices are detected during startup. Others that cannot be identified
reliably, must be configured manually, using the `devices` array. The elements
of this array consist of:
- `addr`: the 7-bit address of the device. If set to 0 a scan is performed, if supported.
- `drv`: the driver id (see below)
- `intr`: and the GPIO of the associated interrupt line (if applicable) plus
  one. I.e. if intr is 0 no interrupt is configured, if intr is 1, GPIO0 will
be the related interrupt line.

Valid drivers are:
	- i2cdrv\_pcf8574
	- i2cdrv\_mcp2300x
	- i2cdrv\_mcp2301x
	- i2cdrv\_pca9685
	- i2cdrv\_pca9685\_npn
	- i2cdrv\_pca9685\_pnp
	- i2cdrv\_pca9685\_xclk
	- i2cdrv\_pca9685\_xclk\_npn
	- i2cdrv\_pca9685\_xclk\_pnp
	- i2cdrv\_ht16k33
	- i2cdrv\_ina219
	- i2cdrv\_si7021
	- i2cdrv\_tca9555
	- i2cdrv\_ssd1306
	- i2cdrv\_sh1106
	- i2cdrv\_ads1013
	- i2cdrv\_ads1014
	- i2cdrv\_ads1015
	- i2cdrv\_ads1113
	- i2cdrv\_ads1114
	- i2cdrv\_ads1115

`OneWireConfig onewire`
-----------------------
The 1-wire bus needs a just single GPIO for communication. This is configured
using the `gpio` field. Additionally, the bus needs a pull-up resistor. The
internal one can be enabled using the `pullup` flag, but this is not
recommended, as it is to weak for most applications.

Finally, some 1-wire devices support use of parasite power. I.e. there is no
dedicated wire for supplying power to the devices needed. Instead, the power
necessary for the devices is "stolen" from the communication bus. This is
supported by the DS18B20 driver of Atrium and can be enabled by setting the
appropriate GPIO for delivering additional power when the communication is
idle.

Be aware that most cheap DS18B20 devices that are not from Maxim, DO NOT
support parasite power.

`repeated GpioCluster iocluster`
--------------------------------
This configuration is needed to configure I/O extenders. The I/O extender are
configured based on their name, which is either the driver name or the driver
name with its bus id and slave id, if multiple devices are attached.

Additionally, you need to specify the GPIO base id, i.e. the first GPIO number
that should be assigned to this cluster, and the number of GPIO ports on this
I/O extender.

After that many devices that are attached to an I/O extender instead of
directly to the micro-controller will work as if they were directly attached.
Be aware that this does not work for devices that need interrupts or have high
performance requirements on the GPIO regarding the timing.

`DisplayConfig display`
-----------------------
The display section supports low count LED displays like 7-segment devices and
high density matrix displays witch 24bit color depth and higher resolution transparently.
In any case the display, if configured correctly, will display variables listed
with the `env` command, and you can toggle between different values using the
`display!set\_mode` action.

First, you need to define `maxx` - i.e. the maximum resolution in x direction.
Next `maxy` must be set, if you have a matrix display, or a multi line text or
digit display.

Then, you need to specify the device type of the display. Valid types are:
	- dt\_sd\_7seg
	- dt\_sd\_14seg
	- dt\_pcf8574\_hd44780u
	- dt\_ssd1306
	- dt\_ssd1309
	- dt\_sh1106
	- dt\_ili9341

Some devices have addtionaly options such as the SSD1306. These can be set in
the `options` bit field.

Insights into `hwcfg.wfc`
=========================
The file for defining the binary format of the hardware configuration and its
structure is using the Wire Format Compiler syntax, which has been derived and
extended from the syntax of protocol buffers.

This file includes multiple configuration sections for different target
controllers as well as a Linux based command-line tool for editing and handling
configuration files based on this format.

Additionally, there are individual options for specific fields that define if a
certain element shall be supported on a specific target configuration. E.g.
there is no touch hardware interface on the ESP8266. Therefore, it makes sense
to skip this part for ESP8266 controllers, as this saves some ROM that can be
used for other purposes.

