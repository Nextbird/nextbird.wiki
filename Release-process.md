# Release process

This is the process to create a new release.
More or less.
I’m still figuring things out, you know.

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

To be continued…