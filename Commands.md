This modules uses laminas-cli
We've some commands:

**./vendor/bin/laminas auth:init**
generates an admin account with login "admin", email "admin@example.com" and password "Secur1ty!"

**./vendor/bin/laminas auth:user:create **
generate an user with parameters (optionals) --login --password --email
missing parameters will be asked for

**./vendor/bin/laminas auth:user:update --login [username]**
updates the user whose login has been given. New values are prompted, and can be left empty if no change

**./vendor/bin/laminas auth:user:password-update --login [username]**
updates the user whose login has been given. The password is asked


