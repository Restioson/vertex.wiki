# Client

## For Developing - Linux
1. Install the latest Rust **nightly** compiler
2. Install gtk+ development libraries  (guide [here](https://gtk-rs.org/docs-src/requirements))
3. Install the openssl development package (`sudo apt install libssl-dev` on Linux)
4. Install OpenAL and libsndfile (guide [here](https://docs.rs/crate/ears/0.7.0))
5. Install [`protoc`](https://developers.google.com/protocol-buffers/)
6. Install `lld`, if it isn't already installed

## For Developing - Windows
1. Install the latest Rust GNU Nightly toolchain (`nightly-x86_64-pc-windows-gnu`)
   - you can set this for just the client workspace by running `rustup default nightly-x86_64-pc-windows-gnu` in the `client/gtk` directory
2. Install [MSYS2](https://www.msys2.org/)
3. Install required dependencies from MSYS2 terminal:
   - GTK: `pacman -S mingw-w64-x86_64-gtk3`
   - Dev Toolchains: `pacman -S mingw-w64-x86_64-toolchain base-devel`
   - OpenAL & libsndfile: `pacman -S mingw-w64-x86_64-libsndfile mingw-w64-x86_64-openal`

## Deploying - Linux

Run `./flatpak/flatpak.sh` in the `client/gtk` directory. It will ask for `sudo` permissions in order to delete the `.flatpak-builder` directory (which currently breaks Cargo). Don't just believe us though, go read the shell script for yourself :)

## Deploying - Windows

Vertex makes use of WiX to produce its installer. To generate the installer, install the `cargo-wix` and `cargo-eval` plugins:
 - `cargo install cargo-wix`
 - `cargo install cargo-eval`

Then, the installer can be produced by running `cargo eval installer`
The resulting `.msi` can be found in `target/release/wix`

If you experience issues when building, ensure `C:\msys64\mingw64\bin` is on your `PATH`

## Cross Compiling for ARM - Ubuntu

**Note:** This is not meant as a one-size-fits-all guide. It is just a collection of notes 

1. Set up a and enter new chroot, sharing `~/.cargo`, `/dev/`, `/proc/`, and the vertex directory (to the chroot's `/root/vertex`, for instance) with `mount --bind [dir] [chroot]/[dir]`.
2. `dpkg --add-architecture armhf`
3. Add `deb [arch=armhf] http://ports.ubuntu.com/ubuntu-ports eoan main universe` to `/etc/apt/sources.list`, substituting
   your codename for `eoan`.
4. `apt update`
5. `apt install libgtk-3-dev:armhf libssl-dev:armhf libdbus-1:armhf libopenal-dev:armhf libsndfile1-dev:armhf` or similar (and the rest of required programs...)
6. `apt install {gcc,g++}-multilib-arm-linux-gnueabihf`
7. `rustup +nightly target add armv7-unknown-linux-gnueabihf`
8. `export PATH=$PATH:~/.cargo/bin`
9. `PKG_CONFIG_ALLOW_CROSS=1 PKG_CONFIG_PATH=/usr/lib/arm-linux-gnueabihf/pkgconfig/ cargo +nightly build --release --features deploy --target armv7-unknown-linux-gnueabihf`
10. Outside of the chroot, `./flatpak/flatpak-armv7.sh`

# Server

## Docker
1. Install Docker and Docker Compose. On Linux, this is as simple as `sudo apt install docker.io docker-compose` 
   (sometimes `docker` instead of `docker.io`).
2. **(Optional)** If you do not already have a certificate, you can get one in two different ways. If you are unsure
   which to pick, the simplest is (i) and it will probably work until the release of the first version of Vertex.
   1. You can get an unverified certificate by self-signing one with OpenSSL 
      [guide](https://www.ibm.com/support/knowledgecenter/SSMNED_5.0.0/com.ibm.apic.cmc.doc/task_apionprem_gernerate_self_signed_openSSL.html).
      This currently works for the client, but in the future, it will trigger a warning or cause an error.
   2. You can get a verified certificate for free with LetsEncrypt through its [Certbot](https://certbot.eff.org/instructions). 
      You may also want to put an Nginx/Apache reverse proxy in front of Vertex so that you don't have to restart it every time 
      to renew a certificate 
      [(guide)](https://medium.com/@mightywomble/how-to-set-up-nginx-reverse-proxy-with-lets-encrypt-8ef3fd6b79e5).
3. Copy your certificate and key files to `server/docker/` (named `cert.pem` and `key.pem` respectively).
4. Run `VERTEX_SERVER_PORT=443 docker-compose up` in the main directory `vertex/` (if this does not work, 
   try `VERTEX_SERVER_PORT=443 sudo docker-compose up`). Add `--build` to the end to rebuild for new updates. 
   To set the password for `key.pem`, edit the values in `vertex/.env`. 

## Without Docker

1. Set up postgresql and create a database called `vertex`. Configure `db.conf` appropriately.
2. Set up a certificate. See the Docker section.
3. Run `cargo +nightly build --release` in `server/`

**Warning:** *First time* (and in general on Docker) compilation may take very long for the server (~10min). Grab a cup 
of coffee ;).

