# YOCTO-DIGEST

`yocto-digest` holds the container used to build Yocto images.

This branch (`wrynose`) targets **Yocto 6.0 Wrynose** (LTS).  
The board layers (NXP i.MX 8M Nano, ST STM32MP135F and Raspberry Pi Zero 2W) and their flashing notes are on the `scarthgap` branch.

## Folder layout

Everything lives under `~/Yocto`, which is mounted in the container as `/home/builder/host`:

```
~/Yocto
├── layers/                         # bitbake, openembedded-core, meta-yocto, meta-openembedded, meta-raspberrypi
├── shared/                         # downloads, sstate-cache and persistent, shared by all builds
├── build-qemu-wrynose-6.0.5-rpm/   # build folder
└── yocto-digest/                   # this repo
```

_Note:  
Each build folder points to `shared/` through `SHARED_DRIVE_PATH` in its `conf/site.conf`.

## Layers

| Repo | Wrynose version |
|---|---|
| bitbake | tag `yocto-6.0.5` (branch `2.18`) |
| openembedded-core | tag `yocto-6.0.5` (branch `wrynose`) |
| meta-yocto | tag `yocto-6.0.5` (branch `wrynose`) |
| meta-openembedded | branch `wrynose` |
| meta-raspberrypi | branch `wrynose` |

Clone them and switch to Wrynose:

```bash
mkdir -p ~/Yocto/layers && cd ~/Yocto/layers
git clone https://github.com/openembedded/bitbake.git
git clone https://github.com/openembedded/openembedded-core.git
git clone https://github.com/yoctoproject/meta-yocto.git
git clone https://github.com/openembedded/meta-openembedded.git
git clone https://github.com/agherzan/meta-raspberrypi.git

for d in bitbake openembedded-core meta-yocto; do git -C $d switch --detach yocto-6.0.5; done
for d in meta-openembedded meta-raspberrypi; do git -C $d switch wrynose; done
```

## Container

`Container/yocto.Containerfile` uses Ubuntu 26.04 LTS and installs the host packages from the
[Yocto 6.0 system requirements](https://docs.yoctoproject.org/6.0.5/ref-manual/system-requirements.html).
It runs as the user `builder` (UID 1000).

Build the image:

```bash
cd ~/Yocto/yocto-digest/Container
podman build -f ./yocto.Containerfile --tag "yocto" .
```

## Building an image

```bash
podman run -it --rm --userns=keep-id:uid=1000,gid=1000 --security-opt label=disable --hostname buildserver \
    -v $HOME/Yocto/:/home/builder/host -v $HOME/Yocto/shared/:/home/builder/host/shared \
    yocto:latest /bin/bash -lc "source layers/openembedded-core/oe-init-build-env build-qemu-wrynose-6.0.5-rpm && bitbake core-image-base"
```

_Note:  
Leave out the `/bin/bash -lc "..."` part to get a shell inside the container instead.
