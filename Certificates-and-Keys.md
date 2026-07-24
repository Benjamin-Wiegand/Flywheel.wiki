# Certificates and Keys

## The problem

This section provides more information about the authentication used in Android Auto, and why certificates and keys are sometimes necessary, and sometimes not necessary to use Flywheel.

If you already know or don't care, skip to the [what to do about it](#what-to-do-about-it) section.

### What they are and why they're needed

Android Auto implements authentication as a part of the connection's SSL/TLS handshake. SSL/TLS is same technology used to encrypt and verify the authenticity of websites you connect to using HTTPS.

During the SSL/TLS handshake, both the phone and headunit present each other a certificate. These certificates are supposed to be endorsed by Google and match the associated private key. If they aren't (and if the headunit or phone actually check this), the connection fails and you get a message like "this headunit failed security checks" or "please check your date and time".

Since the certificate must be endorsed by Google and the private key must be endorsed by the certificate, I cannot generate a certificate and private key to be included in Flywheel. As such, these certificates and keys must be extracted from the Android Auto app.

### Why they're sometimes not needed

Typically DIY, emulated, and aftermarket headunit implementations (which are not Google certified) don't actually have a reason to require a Google endorsed certificate, so they don't. In these cases, you can use Flywheel's self-signed keys without issue, and don't need to extract or import anything.

Official, OEM, and certified aftermarket headunits may not be so nice.

### Why certificates only work for a few months

The most frustrating part about this situation is that the certificates expire a few months after they're issued. When Google releases a new version of Android Auto, they generate a new private key and certificate. 

The certificate has a specific period of validity, usually starting at Jul 4, 2014 and ending a few months after the Android Auto update is released. If you've ever had an old version of Android Auto stop working until you update, this is probably why.

## What to do about it

> [!tip]
> It is advisable to try Flywheel without setting up a custom key/certificate pair first. 
> 
> If that doesn't work, you may need to follow this section.

### Using extracted keys and certificates

#### Obtaining certificates and keys
Instructions for this are not yet available in this repository, but there are multiple ways to go about it if you know what you're doing.

*You may also be able to find working (but usually expired) Android Auto app key/certificate pairs from elsewhere on the Internet. These can work, but **you might have to set the clock back on your headunit to before they expired**. Flywheel will tell you if an imported certificate is expired.*

#### How to create a bundle

If you have a PEM encoded private key and certificate as separate files, you can use a text editor to create the bundle. PEM files are just normal text files with base64 encoded blocks.

Flywheel expects the PEM bundle to contain:
- a single PKCS#8 encoded private RSA key
- one or more X.509 encoded certificates
- the first X.509 certificate in the file must have a public key matching the included private key (usually it has "O=CarService" in the subject)

The bundle should be formatted like:

```
-----BEGIN PRIVATE KEY-----
(base64 encoded data)
-----END PRIVATE KEY-----
-----BEGIN CERTIFICATE-----
(base64 encoded data)
-----END CERTIFICATE-----
-----BEGIN CERTIFICATE-----
(base64 encoded data)
-----END CERTIFICATE-----
```

Usually there are only 1 or 2 certificates, with the first belonging to "CarService", and the optional second belonging to "Google-Automotive-Link".

#### Importing the bundle

1. Expand the 3 dot menu and go to [Settings > Certificates and keys]
2. Import PEM encoded certificate and private key bundle
3. Make sure the "Use Imported Keys" switch is enabled

#### Adjusting the date

As mentioned in [a previous section](#why-certificates-only-work-for-a-few-months), extracted certificates are only valid for a few months after the date of the Android Auto release they were extracted from.

Thankfully, if your headunit allows adjusting the date, you may have an easy way around this. The certificates are usually valid from July 4, 2014 and onward, so you just have to adjust the year to be 2015 (or as close as you can get).

If your headunit does not let you adjust the date or still rejects the the expired certificates, you will have to extract new certificates and keys every few months to use Flywheel on your headunit. Alternatively, you could install an aftermarket headunit which doesn't verify certificates or allows changing the date.

### Alternatives

Some wireless adapters may allow you to effectively bypass this requirement if they provide their own certificates/keys for the headunit connection.

One such example is the AAWireless adapter with passthrough mode disabled.

Please note that since real keys from the Android Auto app are only valid for a few months after creation, these adapters may try to use headunit keys instead, which might not work with your car. (The AAWireless adapter does, for example).
