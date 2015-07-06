The User contains information about the person that is using the application.

##Interface
* `loadProfile(string key, string password = null)` returns an existing profile or creates a new one.

##Sub Modules
The user organizes functionality into a few sub modules.

* [[ts.User.Profile]]

##Mutli-User
This module should be able to support multiple user profiles that can be loaded up by some key (possibly an email or name) with an optional password (for (de/en)cryption purposes). Only one profile may be loaded at any given time.

##Persistent
The user information must be stored in a persistent manner so that it can be loaded again the next time the application loads. The actual profile saving should be handled by the [[ts.User.Profile]] model.

##Secure
If a password is provided the user profile should be encrypted when saved.