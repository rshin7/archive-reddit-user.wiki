# Plaintext Password
I debated greatly whether to take and save the authenticating users password as plaintext or encrypting it. This program uses [praw](https://github.com/praw-dev/praw) to interface with Reddit, and a username and password is required.

We save the user's information in a config.ini file to provide a better experience when using this program- it can be annoying to re-enter credentials upon every load. But it can be argued that leaving a password in plaintext in the user's local directory is unsafe- and I agree. I've considered encrypting the user's password even though it's stored locally but this deviated too much from the original purpose of this program.

A good compromise I found is alert the user to delete their config.ini if they're done using the program.

The plaintext password is only sent to Reddit via praw, it is not seen by me. This is confirmed from the [Reddit Authenticator](https://github.com/rshin7/archive-reddit-user/blob/main/archive_reddit_user/authenticator.py) class.