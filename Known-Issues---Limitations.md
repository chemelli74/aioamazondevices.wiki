# Known Issues

## HTTP 429 (Too Many Request) Errors

These responses tend to be when when updating sensors or when sending announcements to multiple devices in quick succession.

Some of these responses are genuine rate limiting issues which we are working to handle through a retry mechanism but some appear to more like a temporary ban on making that call.   We are investigating.

## Sensors not updating

The sensor data is showing what is returned by Amazon at the point of query.  If you are seeing sensors not updating when you expect to it would be useful to create an Alexa routine that triggers when the sensor in question changes to prove that it is actually updating in Alexa.

Feedback on sensors that are updating in Alexa routines but not through this library would be appreciated.

# Limitations

## Other devices

Currently the library does not include the ability to handle non Alexa devices that may be connected (eg. the Amazon Air Quality Monitor, Echo buttons)), other devices setup in Alexa (eg. Sonos) or smart home devices added via skills.

This functionality maybe added in a future release