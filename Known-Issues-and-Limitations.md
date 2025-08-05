# Known Issues

## HTTP 429 (Too Many Request) Errors

These responses tend to be when when updating sensors or when sending announcements to multiple devices in quick succession.

Some of these responses are genuine rate limiting issues which should now be handled by retry mechanism but some appear to more like a temporary ban on making that call.   We are investigating.

## Sensors not available

You may see `Sensors data not available [/api/phoenix error 'Miscellaneous Persistent Warning'], skipping` and have no sensor available.   This is down to Amazon removing this method of accessing sensor data.   Work is ongoing to try and re-implement this in a different way.

## Sensors not updating

The sensor data is showing what is returned by Amazon at the point of query.  If you are seeing sensors not updating when you expect to it would be useful to create an Alexa routine that triggers when the sensor in question changes to prove that it is actually updating in Alexa.

Feedback on sensors that are updating in Alexa routines but not through this library would be appreciated.

# Limitations

## Country Details

There are a number of factors here but currently this seems to work only if everything is aligned.
If you use a browser where you are already signed into Amazon (standard website) and navigate to https://alexa.amazon.com/api/users/me (replace `.com` with regional domain eg. .co.uk)

In there you will find 
* `countryOfResidence` (top)
* `marketPlaceDomainName` bottom

If these don't all tie together with the country selected there are likely to be issues where either you are unable to sign in or you are unable to send announcements.

To adjust either option you need to go https://www.amazon.com/hz/mycd/preferences/myx#/home/settings/payment (replace `.com` with regional domain eg. co.uk).   If you go to the wrong domain there will be a message telling you that your content and devices are managed by another domain so retry using the stated domain.

When you get to the right domain you will be able to navigate to the preferences tab and see a `Country/Region Settings` option you can expand.

The top option with the button changes `Country/Region Settings`

Below that it will tell you where your devices are linked to with a link to change it (this adjusts `marketPlaceDomainName`)

It would appear these need to be in sync (eg. GB and amazon.co.uk, IT and amazon.it)

## Device Registration

There are potentially issues if the Alexa device is not registered to the specified user.   If you have issues check in the Alexa app that the devices are registered to the same user you are using to login.

## Other devices

Currently the library does not include the ability to handle non Alexa devices that may be connected (eg. the Amazon Air Quality Monitor, Echo buttons)), other devices setup in Alexa (eg. Sonos) or smart home devices added via skills.

This functionality maybe added in a future release
