# Client

## For Developing
1. Install the latest Rust **nightly** compiler
2. Install gtk+ development libraries  (guide [here](https://gtk-rs.org/docs-src/requirements))
3. Install the openssl development package (`sudo apt install libssl-dev` on Linux)
4. Install OpenAL and libsndfile (guide [here](https://docs.rs/crate/ears/0.7.0))

## Deploying - Linux
` flatpak build-init --arch=arm .flatpak-builder/ cf.vertex.gtk org.freedesktop.Sdk org.freedesktop.Platform`
Run `./flatpak/flatpak.sh` in the `client/gtk` directory. It will ask for `sudo` permissions in order to delete the
`.flatpak-builder` directory (which currently breaks Cargo). Don't just believe us though, go read the shell script for
yourself :)

## Cross Compiling for ARM - Ubuntu

**Note:** This is not meant as a one-size-fits-all guide. It is just a collection of notes 

1. Set up a new chroot, sharing `~/.cargo`, `/dev/`, `/sys/`, and the vertex directory.
2. `dpkg --add-architecture armhf`
3. Add `deb [arch=armhf] http://ports.ubuntu.com/ubuntu-ports eoan main universe` to `/etc/apt/sources.list`, substituting
   your codename for `eoan`.
4. `apt update`
5. `apt install libgtk-3-dev:armhf libssl-dev:armhf libdbus-1:armhf libopenal-dev:armhf libsndfile1-dev:armhf` or similar (and the rest of required programs...)
6. `apt install {gcc,g++}-multilib-arm-linux-gnueabihf`
7. `rustup +nightly target add armv7-unknown-linux-gnueabihf`
8. `PKG_CONFIG_ALLOW_CROSS=1 PKG_CONFIG_PATH=/usr/lib/arm-linux-gnueabihf/pkgconfig/ cargo +nightly build --release --features deploy --target armv7-unknown-linux-gnueabihf`
8. Outside of the chroot, `./flatpak/flatpak-armv7.sh`

# Server
