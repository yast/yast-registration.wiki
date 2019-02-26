## Introduction

When using the SCC default server address (https://scc.suse.com) for registration the SSL certificate is already present in the installation system, the SCC certificate is signed by a well known [certificate authority](https://en.wikipedia.org/wiki/Certificate_authority).

But when using a custom SMT or RMT local registration server it is quite common to use a self-signed certificate or a certificate signed by an unknown certificate authority (usually your own).

In that case YaST displays a popup that the SSL communication failed.


## Importing a Self-signed SSL Certificate

YaST supports importing a [self-signed certificate](https://en.wikipedia.org/wiki/Self-signed_certificate) automatically.

> :warning: When importing a self-signed certificate you should verify that the certificate subject and the issuer is correct and that the certificate fingerprint matches the expected value. Importing unknown or not verified certificates is a big security risk!

You should obtain the fingerprint value via a secure channel, the connection to the registration server will be as secure as the way how you verified the certificate. Importing an insecure certificate does not make the connection secure.

## Importing a Certificate Signed by an Unknown Certificate Authority

Such certificates need to be imported manually, YaST cannot import custom certificates automatically.

## Details

The imported certificate is saved to `/etc/pki/trust/anchors/registration-server.pem` file into the installed system. 