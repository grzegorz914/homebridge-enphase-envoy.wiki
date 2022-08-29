Welcome to the homebridge-enphase-envoy wiki!

### Note
* Homebridge Enphase Envoy v4.5.0 and above the minimum required version of Homebridge is 1.3.x.
* If count of all installed devices is grater than 100, the app will stop responding. This is HomeKit limitations, if this happens by You please open the issue, I will look how to fix this.

### Know issues
* If used with Hoobs, there is a possible configuration incompatibilty.
* Envoy with firmware 7.x.x will not work due to new authentications method.
* More info and discusion about authentication method changed and loss of local API connectivity [here](https://support.enphase.com/s/question/0D53m00006ySLuRCAW/unimpressed-with-loss-of-local-api-connectivity-to-envoys)

### Troubleshooting
* If for some reason the device is not displayed in HomeKit app try this procedure:
   * Go to `./homebridge/persist` macOS or `/var/lib/homebridge/persist` for RPI.
   * Remove `AccessoryInfo.xxx` file which contain Your device data: `{"displayName":"Envoy"}`.
   * Next remove `IdentifierCashe.xxx` file with same name as `AccessoryInfo.xxx`.
   * Restart Homebridge and try add it to the Home app again.

### About the plugin
* All devices are detected automatically (Envoy, Q-Relays, AC Batteries, Meters, Microinverters, Ensemble, Encharges, Enpower, WirelessKit).
* Envoy *device ID* is detected automatically, is required to control Power Production.
* Envoy *password* is detected automatically or can be added in config if was already chenged by user.
* Installer *password* is generated automatically, no need generate it manually in external generator anymore.
* For best experiences please use *Controller App* or *EVE app* for iOS, Home app display it as unsupported.
* Home automations and shortcuts can be used to check *Devices* communication level and change *Power Production Mode*.
* MQTT publisch topic *Info*, *Home*, *Inventory*, *Meters*, *Meters Reading*, *Ensemble Inventor*, *Ensemble Status*, *Production*, *Production CT*, *Microinverter*, *Power Mode*, *PCU Comm Level* as payload JSON data.

### Important changes
#### v5.9.0 and above!
* added installer password generator, no need generate it manually in external generator anymore.

#### v5.8.0 and above!
* added automatically *Power peak* reset every day, week, month.

#### v5.7.0 and above!
* added manuall *Power peak* reset in accesorry.
* added automatically *Power peak* reset at midnight.

#### v5.5.0 and above!
* Added MQTT Client.

#### v5.2.15 and above!
* Added system Power Production - Enable/Disable (required *installerPasswd*).
* Finally detects Ensemble, Encharges and Enpower (required *installerPasswd*).

#### v4.x.x and above!
* Version 4.0.0 whole new concept.
* All devices in are detected automatically (Envoy, Q-Relays, AC Batteries, Meters, Microinverters).

#### v3.x.x and above!
* From v3.0.0 the plugin is present as Power Meter and the Power is displayed in (kW) and Energy in (kWh).
* For best experiences please use *Controller App* or *EVE app* for iOS, Home app display it as unsupported.

#### v2.3.x
* The plugin is present as C02(ppm) sensors and the Power is displayed in Watt and Energy in Wh/kWh.
+ Production Current Level (W) - is the current Power production in (W). If the value is (< 0) and display (`-`values) then the PV consumed power from Grid.
* Consumption Current Level Total (W) - is the Total Power Consumption in (W)).
* Consumption Current Level Net (W) - is the Power Consumption from Grid in (W). If the value is (< 0) and display (`-`values) then the Power is exported to the Grid.
* Peak Level (W) - display the Peak Power production/consumption.
* Production Current Level (Wh)/(kWh) - is the Energy production (Lifetime and 7Days in kWh, Today in Wh).
* Consumption Current Level (Wh)/(kWh) - is the Total and Net Energy Consumption (Lifetime and 7Days in kWh, Today in Wh).

## Power Production Control
* You can set task for the Envoy to Enable/Disable power production on the microinverters (required *installerPasswd*).
* On a typical system during daylight hours, the Envoy will execute the task within 15 minutes.
* More info about [Power Production task](https://support.enphase.com/s/article/How-do-I-disable-and-enable-power-production).
