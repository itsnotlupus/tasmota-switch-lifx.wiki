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

The "Associate LED" option will toggle the device LED to match the state of the LIFX lights.  
This works best when the LED on your device is a backlight on your switch or button.

The "Detach relay" option will attempt to detach the relay from your switch or button.  
It must be enabled for the third option to be active.

The "Attach relay while network is down" option implements a failsafe that triggers when the switch can no longer pilot the LIFX lights over a network.  
In that scenario, if this option is enabled, the relay will be re-attached which will allow the device to operate as a traditional switch.  
The LED State will be set to 1 to have it reflect the switch power state.  
The relay will detach again once the device can connect to a network again, and the LED will go back to operating according to the first option.

This deals with the edge case where you somehow lose network across your house, but not power. Notably, this does not apply to scenarios where your internet connection goes down as all network traffic between the switch and the lights is local.  
You can tell that your switch is in failsafe mode by the little *click* noise the relay makes when the switch is used.  

Unfortunately, if your smart lights were off when all this went down, toggling the power will not turn them on.  
Unless you do it [5 times slowly at consistent intervals](https://support.lifx.com/hc/en-us/articles/14508923031191-Hardware-Resetting-your-LIFX), which will hardware reset them and turn them on.  
This gives you a path to turn the lights on reasonably quickly in a situation where they otherwise would not.
