Library logs a warning if an unknown device type is linked to your Amazon account.

# Changes in 2026.3

There are some changes in how models are identified in Home Assistant 2026.3+.   Please update to 2026.3 before reporting

# Logging Issue

Please open an issue [here](https://github.com/chemelli74/aioamazondevices/issues) and provide the following information:

* device type ( Speaker / TV / Headphone, etc. )
* brand
* model
* generation
* whether entities are available in Home Assistant
* whether notify speak/announce work in Home Assistant (#)
* whether speak/announce work in Alexa Mobile App

1. Note: _One device per issue_
1. Note: _Subject of the issue in the form of_ `<brand><type> - Unknown device <code>`

### Testing
(#) for testing the simplest way is to go to developer tools section and actions tab.   In there paste the following
```yaml
action: notify.send_message
target:
  entity_id: notify.study_dot_speak
data:
  message: Test
```
and then switch back to visual mode and change the entity to the speak one created for the unknown device and perform the action.   Now change the entity to the announce one created for the unknown device and repeat.   If you get test output from both calls then this is working

