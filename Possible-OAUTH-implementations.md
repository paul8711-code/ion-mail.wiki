**Work in Progress**

I could also note this somewhere in my personal notes but this way _anyone_ can implement OAUTH based on my research.

So for OAUTH a Client ID is needed. And obviously, no one wants to go through every mail provider and register this **Open Source** project, some would even need payment. A different approach is needed. This approach is basically "Bring your own Client ID":

Users receive a guide which explains to them, how they can get this Client ID. Other Open Source programs do it this way too (I think).

And the rest is easy: just get some [Rust crate](https://docs.rs/oauth2/latest/oauth2/) that handles the login flow and done. Right? No, because OAUTH requires a browser at least once. So if a user doesn't have a Desktop Environment, they can't use the program? Instead, some link with some auth code is printed and the user can choose to open that any way they like. See [this](https://datatracker.ietf.org/doc/html/rfc8628) for more info on how that works.

The last issue is: How will the access token (obtained from OAUTH) be used in the (already used) [imap](https://docs.rs/imap/latest/imap/) and [lettre](https://docs.rs/lettre/latest/lettre/) crates?

imap has a [Trait](https://docs.rs/imap/latest/imap/trait.Authenticator.html) where OAUTH could be implemented.

lettre is (I think) much more straight-forward, as the access token just needs to be obtained and passed into the relay function as the password.

On [this page](https://docs.rs/oauth2/latest/oauth2/#device-authorization-flow) you can see, that the oauth2 crate example not only has the Client ID, but also other things like a Client Secret or some URLs set. Everything except the Client ID should be optional though.

CORRECTION: Not everything except Client ID is optional. Also needed are:
- auth_uri (authorization_endpoint)
- token_uri (token_endpoint)
- device_authorization_url (device_authorization_endpoint)

So how can we retrieve those without hardcoding? Well, almost all email provider websites have an "OpenID Connect Discovery Endpoint". The link would look something like this: `https://provider/.well-known/openid-configuration`

Example for Microsoft: https://login.microsoftonline.com/common/v2.0/.well-known/openid-configuration

Or simpler (Google):
https://accounts.google.com/.well-known/openid-configuration

All that needs to be done this way is ask the user for the URL (only this part: https://provider/). How does the user know those URLs? Examples for the "Top 5 most used Mail providers" are given in the Wiki.

Defining what scopes to use is also easy, as those are also in the OIDC Endpoint.

A cool new strategy for the URLs has been found: [Thunderbird Autoconfig](https://autoconfig.thunderbird.net/v1.1/). With this, I don't think I will have to do this crappy OIDC stuff anymore.