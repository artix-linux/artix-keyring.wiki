# Create the master key
Use the following command to create your master key:

`gpg --full-gen-key`

Please use the following options:
* Type of key: RSA and RSA (default)
* Keysize: 4096
* Valid for: 0
* Real name: Your Name
* Email: yourname@artixlinux.org
* Comment: Artix Master-Key

Make sure to use a strong password.

# Get your fingerprint

`gpg --list-secret-keys --fingerprint`

This command will give show you the fingerprint of your keys, they are needed for various commands in this guide. Here is an example fingerprint:

`BA78 D928 EF4F 3BB3 73DC  6838 9D79 6705 42F3 BE50`

Please remove the spaces from the fingerprint so that it looks like this:

`BA78D928EF4F3BB373DC68389D79670542F3BE50`

# Export your public key
Now you must export your public key:

`gpg --output yourname.pub --armor --export yourfingerprint`

This will export your public key to a file. This file must be sent to all other master key holders, and they will send you theirs. Please send your fingerprint to the other key holders as well, it will make it easier for them to sign your key.

# Import the other persons keys
`gpg --import otherperson.pub`

# Sign and send the keys
`gpg -u yourfingerprint --sign-key otherpersonsfingerprint`

`gpg --send-keys otherpersonsfingerprint`

# Packager key
The packager key you wish to use can be setup how you like, expiration date, name, email, are all of the packagers choice.

For a packager key to be valid in artix, at least 3 of the master keys must sign the packager's key.