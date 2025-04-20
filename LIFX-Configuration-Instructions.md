## Lights selection

The list of LIFX lights is populated by querying your local network, and should appear automatically on the configuration page.  
On a flaky network, you may occasionally see some missing lights, or lights that show a generic "LIFX Device" label.  
If so, refresh the page to nudge it to try to get a more complete list.  

Select the set of lights you want to control from your device.

## Test your selection

The "Lights Off" and "Full Brightness" buttons will send commands to the devices you selected.
*NOTE:* This may not match the list of devices you previously saved. This allows for quick testing of your lights and making sure you're targeting the right ones.
If you see them turning off and on correctly, you can move on to the next section.

## Triggers

Currently, two triggers can be configured.  
The first one will toggle the power on your lights.   
The second one will set your lights at full brightness.  
See the Tasmota documentation on [Rule Trigger](https://tasmota.github.io/docs/Rules/#rule-trigger) to provide your own custom trigger.

## Options

*[Not Implemented]*
- Control of switch LED/backlight behavior.
- Failsafe mode to reattach relay to switch when network is down, enabling basic power control over lights.