# Release process

This is the process to create a new release.
More or less.
I’m still figuring things out, you know.

All of this is happening on an Arch host system,
but most of it should be possible on other distributions as well.

## Git release

Update the version in the following files:

- `README.md` (first line)
- `configure.ac` (first line)
- `meson.build` (second line)
- `ui/about-dialog.ui` (middle)

Commit this with the message `Release $version`.
Then create a signed tag (`git tag --sign $version`) with the same message as the heading, followed by the changelog.
(Ideally, the changelog has been compiled in advance, otherwise go through the `git log` and summarize it.)
Then push the branch and the tag.

## Flathub application

Go to the flathub repository and update the version and commit.
And while you’re at it, also check for new versions of the runtime and other sources.
Then build and install the app using the following command:

```sh
flatpak-builder build --force-clean --install-deps-from=flathub --install --user de.lucaswerkmeister.corebird.json
```

Try it out to check if it works.
If yes, push it.

(Note: the Flathub app hasn’t actually been published yet, so the above is hypothetical for now.
Also, the `de.lucaswerkmeister.corebird` name might change in the future.)

## Ubuntu packages

If you don’t have them yet, create the base images with the following commands:

```sh
time sudo mkosi --default /dev/null --distribution ubuntu --release bionic --format subvolume --output /var/lib/machines/Ubuntu-Bionic-Base --cache /var/cache/apt/archives/
sudo machinectl read-only Ubuntu-Bionic-Base yes
time sudo mkosi --default /dev/null --distribution ubuntu --release cosmic --format subvolume --output /var/lib/machines/Ubuntu-Cosmic-Base --cache /var/cache/apt/archives/
sudo machinectl read-only Ubuntu-Cosmic-Base yes
```

### Bionic

Clone a version of the base image that’s specific to this release, then boot and enter it.
(Ubuntu containers apparently don’t have working networking when not booted properly, so we can’t just use `systemd-nspawn --ephemeral Ubuntu-Bionic-Base`.)

```sh
sudo machinectl clone Ubuntu-Bionic-Base Ubuntu-Bionic-Corebird-1.7.4.2
sudo machinectl start Ubuntu-Bionic-Corebird-1.7.4.2
sudo machinectl shell Ubuntu-Bionic-Corebird-1.7.4.2
```

Set up working networking inside the container, which is complicated for some reason.

```sh
systemctl start systemd-networkd
unlink /etc/resolv.conf
printf '%s\n' 'nameserver 1.1.1.1' > /etc/resolv.conf
```

These commands run in the container; in addition to this, `systemd-networkd` needs to run outside as well.

Some build setup.

```sh
cat >> /etc/apt/sources.list << 'EOF'
deb-src http://archive.ubuntu.com/ubuntu bionic main

deb http://archive.ubuntu.com/ubuntu bionic universe
deb-src http://archive.ubuntu.com/ubuntu bionic universe
EOF
apt update
apt build-dep corebird
apt install git wget
```

Set up the source code.

```sh
git clone https://github.com/lucaswerkmeister/corebird.git
cd corebird
wget http://archive.ubuntu.com/ubuntu/pool/universe/c/corebird/corebird_1.7.4-2.debian.tar.xz
tar xf corebird_1.7.4-2.debian.tar.xz
cat - debian/changelog > debian/changelog.new << EOF
corebird (1.7.4.2-1) unstable; urgency=medium

  * New upstream

 -- Lucas Werkmeister <mail@lucaswerkmeister.de>  $(date -R)

EOF
mv debian/changelog.new debian/changelog
printf '3.0 (native)' >| debian/source/format
```

Moment of truth: build the package:

```sh
dpkg-buildpackage --unsigned-source --unsigned-changes
```

If this works, there should now be a `../corebird_1.7.4.2-1_amd64.deb` file.
(Debian likes to put build results in the parent directory, I’m not sure why.)
Copy it out of the build machine.
(We’re back in the host shell now.)

```sh
sudo machinectl copy-from Ubuntu-Bionic-Corebird-1.7.4.2 /root/corebird_1.7.4.2-1_amd64.deb corebird_1.7.4.2-1_amd64_bionic.deb
sudo chown $USER: corebird_1.7.4.2-1_amd64_bionic.deb
```

### Cosmic

Same as Bionic, except updating the name everywhere.

```sh
sudo machinectl clone Ubuntu-Cosmic-Base Ubuntu-Cosmic-Corebird-1.7.4.2
sudo machinectl start Ubuntu-Cosmic-Corebird-1.7.4.2
sudo machinectl shell Ubuntu-Cosmic-Corebird-1.7.4.2

systemctl start systemd-networkd
unlink /etc/resolv.conf
printf '%s\n' 'nameserver 1.1.1.1' > /etc/resolv.conf

cat >> /etc/apt/sources.list << 'EOF'
deb-src http://archive.ubuntu.com/ubuntu cosmic main

deb http://archive.ubuntu.com/ubuntu cosmic universe
deb-src http://archive.ubuntu.com/ubuntu cosmic universe
EOF
apt update
apt build-dep corebird
apt install git wget

git clone https://github.com/lucaswerkmeister/corebird.git
cd corebird
wget http://archive.ubuntu.com/ubuntu/pool/universe/c/corebird/corebird_1.7.4-2.debian.tar.xz
tar xf corebird_1.7.4-2.debian.tar.xz
cat - debian/changelog > debian/changelog.new << EOF
corebird (1.7.4.2-1) unstable; urgency=medium

  * New upstream

 -- Lucas Werkmeister <mail@lucaswerkmeister.de>  $(date -R)

EOF
mv debian/changelog.new debian/changelog
printf '3.0 (native)' >| debian/source/format

dpkg-buildpackage --unsigned-source --unsigned-changes
exit

sudo machinectl copy-from Ubuntu-Cosmic-Corebird-1.7.4.2 /root/corebird_1.7.4.2-1_amd64.deb corebird_1.7.4.2-1_amd64_cosmic.deb
sudo chown $USER: corebird_1.7.4.2-1_amd64_cosmic.deb
```

## Arch package

Arch’s `makepkg` *really* doesn’t want to run as root,
so setting up a build container just makes things more painful than necessary
because we’ll have to set up a non-root user in there.
Instead, we do the build directly on the host system.

```sh
cd /tmp
mkdir corebird-1.7.4.2-arch
cd corebird-1.7.4.2-arch
```

Download the updated `PKGBUILD`.
(The changes are substantial enough that I didn’t want to bother scripting them;
this’ll probably end up on the AUR soon enough anyways.)

```sh
https://gist.githubusercontent.com/lucaswerkmeister/6a74cfaf7a4834ccb7554e6c6b516a0f/raw/c549e382b834bfdc9827111cd5c0bc9eb3237fbe/PKGBUILD
```

Build the package.

```sh
makepkg
mv corebird-1.7.4.2-1-x86_64.pkg.tar.gz corebird-1.7.4.2-1-x86_64_arch.pkg.tar.gz
```

## Debian Stretch package

If you don’t have it yet, create the base image with the following commands:

```sh
time sudo mkosi --default /dev/null --distribution debian --release stretch --format subvolume --output /var/lib/machines/Debian-Stretch-Base --cache /var/cache/apt/archives/
sudo machinectl read-only Debian-Stretch-Base yes
```

Clone a version of the base image that’s specific to this release, then boot and enter it.
(`machinectl shell` isn’t working here, no idea why.)

```sh
sudo machinectl clone Debian-Stretch-Base Debian-Stretch-Corebird-1.7.4.2
sudo machinectl start Debian-Stretch-Corebird-1.7.4.2
sudo systemd-run -qt -M Debian-Stretch-Corebird-1.7.4.2 /bin/bash
```

Set up working networking inside the container (easier than in Ubuntu, apparently).

```sh
systemctl start systemd-networkd
```

Some build setup.

```sh
cat >> /etc/apt/sources.list << 'EOF'
deb-src http://deb.debian.org/debian stretch main
EOF
apt update
apt build-dep corebird
apt install git wget
```

Set up the source code.

```sh
git clone https://github.com/lucaswerkmeister/corebird.git
cd corebird
wget http://deb.debian.org/debian/pool/main/c/corebird/corebird_1.7.4-2~bpo9+1.debian.tar.xz
tar xf corebird_1.7.4-2~bpo9+1.debian.tar.xz
cat - debian/changelog > debian/changelog.new << EOF
corebird (1.7.4.2) unstable; urgency=medium

  * New upstream

 -- Lucas Werkmeister <mail@lucaswerkmeister.de>  $(date -R)

EOF
```

Moment of truth: build the package:

```sh
dpkg-buildpackage --unsigned-source --unsigned-changes
```

If this works, there should now be a `../corebird_1.7.4.2_amd64.deb` file. (Debian likes to put build results in the parent directory, I’m not sure why.) Copy it out of the build machine. (We’re back in the host shell now.)

```
sudo machinectl copy-from Debian-Stretch-Corebird-1.7.4.2 /corebird_1.7.4.2_amd64.deb corebird_1.7.4.2_amd64_stretch.deb
sudo chown $USER: corebird_1.7.4.2_amd64_stretch.deb
```

To be continued… Fedora?