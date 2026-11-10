# Tests

* [#1239](https://github.com/chemelli74/aioamazondevices/pull/1239) - Media tests
* [#1240](https://github.com/chemelli74/aioamazondevices/pull/1240) - Notification tests
* [#1241](https://github.com/chemelli74/aioamazondevices/pull/1241) - Sequence tests
* [#1242](https://github.com/chemelli74/aioamazondevices/pull/1242) - http/2 tests
* [#1244](https://github.com/chemelli74/aioamazondevices/pull/1244) - dnd, todo and history tests
* [#1245](https://github.com/chemelli74/aioamazondevices/pull/1245) - login tests

# 2026.12
* [#1238](https://github.com/chemelli74/aioamazondevices/pull/1238) - ToDo list debounce
* [#1156](https://github.com/chemelli74/aioamazondevices/pull/1156) - Follow `nextToken` in todo lists (needs some work)
* [#1040](https://github.com/chemelli74/aioamazondevices/pull/1040) - Thermostat
* [#1104](https://github.com/chemelli74/aioamazondevices/pull/1104) - Push notifications
* [#1232](https://github.com/chemelli74/aioamazondevices/pull/1232) - Friendly names in supported modes
* [#783](https://github.com/chemelli74/aioamazondevices/pull/783) - Use different volume endpoint
* [#1263](https://github.com/chemelli74/aioamazondevices/pull/1263) - Amazon Plug support (Need to confirm UK model)

#Remaining

## Voice History
There are two distinct issues here.
- Non Amazon devices appear not to return `DeviceInfo` meaning they ignored
- history is not there when we call (suggests up to an 8s delay)
[#1021](https://github.com/chemelli74/aioamazondevices/pull/1021) and [issues/1211](https://github.com/chemelli74/aioamazondevices/issues/1211) apply (PR needs some work I think as it tries to address both)

## Media Sessions
Currently we have issues with media playback and groups.

## Login by Code
As suggested by Audible integration developer we probably want to look at the auth by code method they are using to bypass Amazon making changes going forward

## Little bits
* FireTV sequences ([#734](https://github.com/chemelli74/aioamazondevices/pull/734)) - bespoke actions in HA?
* Device Prefs ([#735](https://github.com/chemelli74/aioamazondevices/pull/735)) - Allows us to read locale / timezone from device settings rather than inferring