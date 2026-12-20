# Fixes
* ~~[#1306](https://github.com/chemelli74/aioamazondevices/pull/1306) - Don't send sequences to unknown devices~~
* ~~[#1348](https://github.com/chemelli74/aioamazondevices/pull/1348) - `name` redaction~~
* ~~[#1320](https://github.com/chemelli74/aioamazondevices/pull/1320) - Online devices count~~

# 2027.1
* [#1361](https://github.com/chemelli74/aioamazondevices/pull/1361) - Media Sessions
* [#1368](https://github.com/chemelli74/aioamazondevices/pull/1368) - Shuffle
* [#1238](https://github.com/chemelli74/aioamazondevices/pull/1238) - ToDo list debounce
* [#1156](https://github.com/chemelli74/aioamazondevices/pull/1156) - Follow `nextToken` in todo lists (needs some work)
* [#783](https://github.com/chemelli74/aioamazondevices/pull/783) or [#1401](https://github.com/chemelli74/aioamazondevices/pull/1401) - Volume changes
* [#1310](https://github.com/chemelli74/aioamazondevices/pull/1310) - Notes on todo list
* [#1373](https://github.com/chemelli74/aioamazondevices/pull/1373) and [#1399](https://github.com/chemelli74/aioamazondevices/pull/1399)- Multiple Timers & Control

#Remaining

## Comms endpoints
Logging and availability of sensors

## Notification controls
[#1287](https://github.com/chemelli74/aioamazondevices/pull/1287) - ability to create / delete / amend notifications.   PR is just alarms but could be useful for timers (particularly with timer lists) and reminders too

## RTC Session support
[#1297](https://github.com/chemelli74/aioamazondevices/pull/1297)

## Voice History
There are two distinct issues here.
- Non Amazon devices appear not to return `DeviceInfo` meaning they ignored
- history is not there when we call (suggests up to an 8s delay)
[#1021](https://github.com/chemelli74/aioamazondevices/pull/1021) and [issues/1211](https://github.com/chemelli74/aioamazondevices/issues/1211) apply (PR needs some work I think as it tries to address both)

## Login by Code
As suggested by Audible integration developer we probably want to look at the auth by code method they are using to bypass Amazon making changes going forward
[1413](https://github.com/chemelli74/aioamazondevices/pull/1413)

## Little bits
* FireTV sequences ([#734](https://github.com/chemelli74/aioamazondevices/pull/734)) - bespoke actions in HA?
* Device Prefs ([#735](https://github.com/chemelli74/aioamazondevices/pull/735)) - Allows us to read locale / timezone from device settings rather than inferring