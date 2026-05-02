I could also note this somewhere in my personal notes but this way _anyone_ can implement OAUTH based on my research.

So for OAUTH a Client ID is needed. And obviously, no one wants to go through every mail provider and register this **Open Source** project, some would even need payment. A different approach is needed. This approach is basically "Bring your own Client ID":

Users receive a guide which explains to them, how they can get this Client ID. Other Open Source programs do it this way too (I think).

And the rest is easy: just get some [Rust crate](https://docs.rs/oauth2/latest/oauth2/) that handles the login flow and done. Right? No, because OAUTH requires a browser at least once. So if a user doesn't have a Desktop Environment, they can't use the program? Instead, some link with some auth code is printed and the user can choose to open that any way they like. See [this](https://datatracker.ietf.org/doc/html/rfc8628) for more info on how that works.