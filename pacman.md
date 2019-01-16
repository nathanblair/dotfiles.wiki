# Install packages from pkglist.txt
    pacman -S --needed  $(comm -12 <(pacman -Slq | sort) <(sort pkglist.txt))

## PkgList
See [here](../../blob/master/repos/pkglist.txt)
