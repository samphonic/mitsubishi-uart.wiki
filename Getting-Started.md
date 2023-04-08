### Hardware Setup

**Caveat Utilitor:** I have only personally tested this on a MSZ-GL06NA, and even then not very thoroughly.  Proceed with caution so you don't mess up your HVAC.  (Though I think this is all relatively safe)

There are some decent instructions [here](https://github.com/SwiCago/HeatPump#demo-circuit) and [here](https://github.com/akamali/mhk1_mqtt) to help figure out wiring.  Eventually hopefully we can add a more comprehensive setup here.  Essentially though, you'll want to make the following connections:
* Heatpump 5v -> microcontroller or voltage regulator
* HP ground -> MC ground
* HP RX -> MC TX
* HP TX -> MC RX

If you're going to also connect a thermostat or Kumo, you can bridge 5v, 12v, and ground straight across, and you'll just connect the TX/RX lines from the thermostat to the microcontroller on a second set of pins.

It's preferable to use hardware UART pins if available, but I had a fair amount of success using two software UART instances on an esp8266 so it's not a hard requirement.

### ESPHome Basic Config

``` yaml
external_components:
  - source:
      type: git
      url: https://github.com/Sammy1Am/mitsubishi-uart
      ref: main
```
This will pull the code necessary for this integration from GitHub.  Currently there aren't any release tags, so ref `main` just pulls the latest commit.

``` yaml
uart:
  - id: hp_uart
    baud_rate: 2400 #9600 for some systems
    parity: EVEN
    rx_pin:
      number: GPIO3
    tx_pin:
      number: GPIO1
```

First you'll need to define the UART component for interfacing with your heat pump.  Parity must be even, 2400 or 9600 baud (depending on the system), and if you have hardware UART pins available they're recommended.

``` yaml
logger:
  baud_rate: 0
```
If you're using the primary UART (for example GPIO1/3 on the ESP8266), you'll need to disable serial logging.

``` yaml
mitsubishi_uart:
  id: heat_pump
  
  #ID of UART components connected to heat pump/thermostat
  hp_uart: hp_uart 
  #tstat_uart: tstat_uart #Uncomment only if you have a thermostat connected

  #If true, the microcontroller will not generate any packets of its own and only 
  # listen (only really useful with thermostat, but good for testing)
  passive_mode: false

  #If true, the microcontroller will forward packets between a thermostat and the heat pump
  forwarding: false

  #Recommend something like 5-120 seconds here.  This will affect the lag between
  # a change in Home Assistant and seeing that change reflected in the current state of the components.
  update_interval: 5s
```
This is the basic configuration section that defines the mUART component, its hardware connections, and settings.  This is required.

```yaml
climate:
  - platform: mitsubishi_uart
    name: "Office Heat Pump"
    muart_id: heat_pump
```
The climate component is *technically* optional, but is the primary representation of your heat pump in ESPHome.  You should probably add this.

```yaml
select:
  - platform: mitsubishi_uart
    muart_id: heat_pump
```
This will add a select component for vertical vane direction (for units that support it), and for choosing the temperature source (defaults to just Thermostat and Internal Temperature as options, but more sensors can be added (see below)).

```yaml
sensor:
  - platform: mitsubishi_uart
    muart_id: heat_pump
```
This will add a collection of additional sensors to surface data from the heat pump that doesn't map into the climate component.

### Other Configuration Options
```yaml
sensor:
  - platform: template
    id: fake_temp
    name: "Fake Temperature"
    lambda: |-
      return 19.5;
    update_interval: 60s

select:
  - platform: mitsubishi_uart
    muart_id: heat_pump
    source_sensor_ids: ["fake_temp"]
```
It's possible to add additional sensors (returning values as degrees Celsius!) to the select component.  This allows you to choose which temperature the unit uses as the current room temperature (using template sensors, you could also e.g. use the average of several rooms).