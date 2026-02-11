# Known Issues

## Authentication issues in Asia Region

It appears that Japan and Australia do not use the same global login as elsewhere (this appears to be a recent change in Australia).
This is preventing authentication.

## Too many requests for path ['xxx']

Rate limiting has been introduced that means that we are unable to get sensor data.   We are working to try and find a balance but this may result in sensors becoming unavailable due to this.   If you do not need sensor data (including DND) then you can disable polling on the integration which will largely avoid these issues.

## Sensors not updating

The sensor data is showing what is returned by Amazon at the point of query.  If you are seeing sensors not updating when you expect to it would be useful to create an Alexa routine that triggers when the sensor in question changes to prove that it is actually updating in Alexa.

Feedback on sensors that are updating in Alexa routines but not through this library would be appreciated.

# Limitations

## Other devices

Currently the library does not include the ability to handle non Alexa devices that may be connected (eg. Echo buttons, Amazon Thermostat)), other devices setup in Alexa (eg. Sonos) or smart home devices added via skills.

This functionality maybe added in a future release
