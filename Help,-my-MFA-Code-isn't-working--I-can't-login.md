Since the MFA authentication currently being used by Omniwallet leverages a [Time-based One-time Password Algorithm](https://en.wikipedia.org/wiki/Time-based_One-time_Password_Algorithm), the most common cause of MFA login/authentication issues comes from a sync problem where the time of the users MFA device does not match the time being used by the server when validating the MFA code. 

The quickest/simplest solution is to check your device and make sure the time is accurate and/or force the MFA software on your device to resync itself. 

When using Google Authenticator you can follow [these instructions from Google](https://support.google.com/accounts/answer/185834?hl=en#sync). 

If you are using something different, consult the documentation for your device/software. 