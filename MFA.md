
## Description
MFA, _Multi Factor Authentication_, since this application is based on mental health we also wanted to provide peace of mind to the employees, in case they want they can have multi-factor authentication. 

The most common way to do that right now is either using `sms`,`call` or `Third-party Service`, all of these have their own security problems which are outside of the scope of this document but I will provide some articles for reference.
- [Top 5 reasons not to use SMS for multi-factor authentication](https://www.techrepublic.com/article/top-5-reasons-not-to-use-sms-for-multi-factor-authentication/)
- [Microsoft urges users to stop using call & SMS-based multi-factor authentication](https://www.zdnet.com/article/microsoft-urges-users-to-stop-using-phone-based-multi-factor-authentication/)
- [Third-party access: the forgotten security risk](https://www.techradar.com/news/third-party-access-the-forgotten-security-risk)

At its core the main issue is relying on a third-party to provide you access to your credentials, in this application, we use the Secure Enclave of the existing device or a third-party hardware Secure Enclave like [Yubiko](https://www.yubico.com/),[Ledger](https://www.ledger.com/) or any hardware software that is [Fido2 Compliant](https://fidoalliance.org/fido2/)

## How does it work?
Most browsers right now support an API called `Webauthn` which enables the browser to interact with the secure enclave of the running hardware or to give access to ports, or protocols like Bluetooth, that serves a an MFA device, these devices *NEVER* talk directly to the internet so hackers can't access that and they only serve to sign requests.

In the application, the employees are able to add any amount of key for the multiple devices examples of this would be.

If you use the application on a laptop, you could connect a Secure Enclave like **Ledger** and use that as your MFA, _but what happens if you are in an iPhone_.

Each hardware has its own Secure Enclave, in the case of an iPhone it would be either `FaceID` or `TouchID`, if you have an iPad Air, iPad mini 2, or iPad it would be `TouchID`, any iPad Pro would be `FaceID`.

New Android has its own versions of `FaceID` or `TouchID`, so you can use any of those and add the public key of those physical devices and use that for your multi-factor authentication.