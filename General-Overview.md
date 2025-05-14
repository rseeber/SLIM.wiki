# Big Picture
This library basically cares about two things. Handling **Logins** and **Cookies**. Logins are stored to the file `data/users.txt`, while the cookies are stored in `data/cookies.txt`. The users basically need to be stored between sessions (how are you going to run a login server without storing users credentials in a long-term database?), but the cookies are up to you if you think your use case would benefit from storing them to a file, or invalidating all cookies between reboots.

# Cryptography
This library handles all the hard details for you. Simply call functions such as `addUser()` or `loginAsUser()`, but on the back end, it takes care of managing a hashed and salted database of user passwords, using a cryptographically secure hashing function (SHA256, with plans to expand to include even more options in future versions).

In addition, it handles the creation and automatic invalidation of temporary login tokens that can act like web cookies. These tokens are created randomly, and in theory should not be vulnerable to attacks, since they cannot easily be guessed.