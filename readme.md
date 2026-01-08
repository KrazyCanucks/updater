# Updater

Console bash script to make it easier to update packages (auto updaters only)

## Install
Download file, than make it executable: `chmod +x upd.sh`
Copy the file to `/usr/bin` without extension: `sudo cp upd.sh /usr/bin/upd`
type `upd` from console and run it :)

## Change Log
- Added Nala as a fourth option as I like it over using apt directly.  I left the apt in as well for more options.
- Add option to use parameter to pass selection when running to help automate it more.  Now can add to startup script if you wanted.
- added " --assumeyes" to flatpak update
- added " --assume-yes" to nala upgrade

## Copyright
None ;)

## Credit for code
really liked this code so added to it.
https://gist.github.com/EdinUser