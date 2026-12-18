check the original for what this does.  I just forked this so I could build windows (x86 only) prereleases whenever I want. Prereleases should more or less follow the naming for major revisions, if you want to make (windows) prereleases yourself, fork this and run the manual prerelease action.

The exe that gets built has the prerelease number included in the ProductVersion metadata so you can use something like powershell to open the most recent exe from a folder with multiple other versions
