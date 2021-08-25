Supported Displays of Atrium
============================
Atrium has integrated display support that currently only allows
visualizing variables that can also be queried with the `env` command.
Therefore, the internal `clock` application provides different display
modes that visualize the relevant data depending on the capabilities of
the attached display.

Configuring displays involves the `hwconf` command or the `atriumcfg`
offline tool. The display must be specified with its type and
dimensions. If the device can be detected automatically then no device
specific configuration is necessary.

OLEDs
-----
Below is a sample setup of an ESP32 with an SSD1306 OLED and a BMP280
sensor (temperature and pressure). Both devices are attached via an I2C
bus that has the required external pull-up resistors. Omitting these may
lead to instable or non-operational communication on the I2C bus. The
BMP280 additionally needs the CSB line pulled high and SDO tied to a
specific level (choose high or low as you like). The SDO line defines
the I2C address of the BMP280, so it is only relevant if you want to use
2 BMP280 to be able to address both of them.

To configure the SSD1306, set `display.type` to `dt_ssd1306`.
Addittionally, `display.options` need to be set to the right value. For
SSD1306 `options` can have following values:
- 0x8: inverted scan
- 0x10: alternating rows
- 0x20: right-to-left mapping 

So, for this example the hardware configuration is as follows:

```
> hwconf json
{
  "magic":2924801483,
  "i2c":[
      {
        "port":0,
        "sda":16,
        "scl":17,
        "freq":100000,
        "xpullup":true
      }
  ],
  "display":{
    "type":"dt_ssd1306",
    "options":16,
    "maxx":128,
    "maxy":64
  }
}
OK.
>
```

The documentation for this is still on the TODO list...  If the OLED is
configured correctly, Atrium will present a splash screen with its
version on the OLED while booting and waiting for a WiFi connection.

[[ pic/oled-splash.jpg ]]

Once the WiFi connection is established, Atrium switches the
display to clock mode. 

[[ pic/oled-clock.jpg ]]

Using the action `clock!switch_mode` the sensor values of the also
attached BMP280 can be displayed. Below you can see the ambient air
pressure value as an example.

[[ pic/oled-press.jpg ]]

The clock mode also provides a stop watch that is visualized with a
different font than the other modes. The reason for this is that this
allows a high performance display update rate that makes it possible to
show the running clock watch fast enough so that you can see also the
10ms digit running smoothly.


7-/14-Segement LEDs
-------------------
Similar, a 7- or 14-segment display can be attached. In this case the configuration is only slightly different:

```
> hwconf json
{
  "magic":2924801483,
  "button":[
      {
        "name":"button@0",
        "gpio":0,
        "pull_mode":3
      },
      {
        "name":"button@2",
        "gpio":2,
        "pull_mode":3
      }
  ],
  "ws2812b":{
    "gpio":14,
    "nleds":8
  },
  "i2c":[
      {
        "port":0,
        "sda":5,
        "scl":4,
        "xpullup":true
      }
  ],
  "display":{
    "type":"dt_sd_14seg",
    "maxx":4,
    "maxy":1
  }
}

OK.
>
```

The `dt_sd_14seg` and `dt_sd_7seg` setting are looking for a HT16K33 or MAX7219 on the I2C and uses it accordingly. The clock application will shortly display the name of the variable that will be displayed, after presenting its value. So you can toggle through the different measurements in a similar fashion.

Below you can see a protoype setup with a BME280, a SGP30, and a 4 digit
14-segment LED. The first pictures shows the device in clock mode, the
seconde after pressing a button to trigger the action
`clock!switch_mode` and get to the humidity display mode, which is
announced by the short form "HUMI". This text quickly disappears and
then the value of the humidity measurement is shown, as visible on the
last picture:

[[ pic/14seg-clock.jpg ]]
[[ pic/14seg-humid-t.jpg ]]
[[ pic/14seg-humid-v.jpg ]]

