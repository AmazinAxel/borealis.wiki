There is some implicit setup for new devices. It is minimal, but necessary for daily driving a system.

## Pass

I use a GPG `pass` store for my passwords. It's very secure and works great in the browser. To set this up for other devices:

Copy your gpg key to a USB drive. Import it: `gpg --import <your key>.asc` and get its key: `gpg --list-secret-keys --keyid-format LONG`

Clone the git repo from the homelab: `git clone ssh://alec@alechomelab.local/media/pass ~/.password-store`

Then just run `pass init <your key id from earlier>` and you're done! PassFF will read from this automatically and running the integrated system sync command will keep your passwords up-to-date!

## Homelab

todo
