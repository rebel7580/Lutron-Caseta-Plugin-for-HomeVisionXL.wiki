## Revision : 1.36
Date : 2021/6/9 1:2:2

Description :
- Fix status handling in mqttReady
- Move Caseta sendDiscovery from mqtt to here.
- Requires MQTT plug-in 1.104 or later.

## Revision : 1.34
Date : 2021/3/27 19:28:35

Description :
- Add "-nodevice" to haObjectDiscovery to supress adding entity to HA device.
- Provide discoverable devices to MQTT via getDiscovDevices
- Allow all versions of standard topic templates in Discovery.
- Requires MQTT plug-in 1.100 or later.

## Revision : 1.32
Date : 2021/3/14 22:2:58

Description :
- Add model to allow choice for non-dimming devices vs lights.
- Add Home Assistant Discovery in conjunction with the MQTT plug-in.
- Fix whitespace.

## Revision : 1.25
Date : 2020/10/18 0:39:7

Description :
- Add toggle as possible action.
- Fix bug with use of sendCmd in netioaction
- Add mqttReady to resubscribe when mqtt is connected.
- Change  mqttComm call to add callback (mqtt 1.75 or later)
- Add casetaStatus callback for processing stat msgs.
- Add call to  topicTemplate.
- Add network fail log recovery.
- Remove % from level in netio.

## Revision : 1.21
Date : 2019/11/8 17:54:59

Description :
- Make changes to connect/disconnect code to allow switch activity even if hv controller is not connected, and modify places where controller is accessed to test for connectivity first.
- Change some debug lines to casetaLog lines to log more connection info.
- Fix casetaLogs to be consistent
- Move test for valid device ID.
- Fix typo in title for config file select dialog
- Fix MQTT name bug in processDevice
- Reorder tabs
- Fix tab and list column sizing
- Make sure edit button is centered
- Cemove some commented out lines, esp in config
- Change Device button names to include device name
- Widen device name column
- getCasetaConfig: clear buttons for each device
- Add ON right-click menu for "devices"
- Disable inappropriate right-click menu entries for "devices"
- Add in cfg_devicetype to disable not allowed items in config dialog
- Add "Devices" from Caseta config to pick up pico button "on" presses for processing.
- Do a better job of validating reads from Caseta hub for good ids and levels
- Remove possible curly braces in names/topics with spaces in them.
- sendData: add in recovery attempt if channel failure.
- Allow setting of log file extension via Config screen

## Revision : 1.9
Date : 2018/10/14 16:19:50

Description :
- Allow a netio "get" command to have status_type as an optional parameter.

- Change netio to return any of state, status, image, slider, name, namestate, or namestatus.
- Allow netioaction and serial commands to use "on 0-100" format.
- Truncate level to INT on mqtt payload
- Fix rightclick menu to use 0 for off and 100 for on to be compatible with new sendCmd.
- Fix bug in sendCmd if in form "name state".
- Fix bug if returned level from caseta is empty.

-change sendCmd to support  "on percent".
-clean up some whitespace

## Revision : 1.6
Date : 2018/7/30 22:1:32

Description :
- Update to version 2.0
- Prevent device updates from changing config screen, if showing.
- Minor language changes for bridge

## Revision : 1.5
Date : 2018/7/26 21:7:35

Description :
- Add in flag, variable and macro setting/run capability
- Fix some issues with mixed up receive data from hub
- Move device related logging to device specific from general.
- Don't start client connection to hub until connected to controller.

## Revision : 1.4
Date : 2018/7/11 22:3:59

Description :
enhance logging

## Revision : 1.3
Date : 2018/7/11 0:39:46

Description :
Initial version
