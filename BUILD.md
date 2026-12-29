# Audioteka 24600 · Innioasis Y2

The Y2Linux source revision is 0988e2331332f78341fdd9774fb0509122e74976. The Y2Reborn source revision is 44806dbb5c80829e412ece60e9b47476e25b13c6. This export includes the production sources, build scripts, artwork, pinned Rust dependencies and the Go overlay sources. It omits Git history, prebuilt Go executables, development media fixtures, raw hardware observations, the web site and personal data. Local snapshot IDs and build timestamps will differ.

Use a Linux x86-64 build host with Git, bubblewrap, Go 1.27.5, Rust 1.99.0 and the cross-build prerequisites in the paired projects. Put dependencies-24600.tar alongside this file. From the extracted source directory run

    bash build-generic.sh
    mkdir -p Y2Reborn/assets/fixtures
    touch Y2Reborn/assets/fixtures/.keep
    cp -a generic-overlay/. Y2Linux/buildroot/board/y2/production-overlay/
    for repo in Y2Linux Y2Reborn; do
      (cd "$repo" && git init && git add -f . && git commit -m 'Local 24600 source snapshot') || exit 1
    done
    mkdir -p Y2Linux/.cache
    tar -xf dependencies-24600.tar -C Y2Linux/.cache
    (cd Y2Linux/.cache && sha256sum -c ../../evidence/source-cache.sha256)
    cd Y2Linux
    python3 tools/production/build.py --public --output out/audioteka-build

The cache includes Linux 6.18.56, Buildroot 2026.08, FFmpeg 9.0.2 and fdk-aac-free 2.0.3. See evidence for the package inventory, notices, hashes, kernel and Buildroot configuration. Paths in configurations use /project for the build root. The recipe inventory derives from the 23600 platform with the updated platform tree ID. Local packages have sources in this export. The archive is provided free of charge. An independently built image does not carry an official update signature.

FFmpeg is dynamically linked under LGPL 2.1 or later. See evidence/ffmpeg-config.h and evidence/notices/ffmpeg. Rebuild the shared libraries with the corresponding Buildroot recipe to replace them. The separate Bluetooth AAC implementation uses the stripped AAC-LC variant without SBR and PS. See evidence/notices/fdk-aac/NOTICE. See evidence/notices/libldac/libldac/NOTICE for Sony product certification requirements. No product certification or patent rights are asserted. Lucide 0.468.0 icons were rasterized for the home menu. The license is in Y2Reborn/assets/icons/LUCIDE-LICENSE. Other components retain their respective licenses. Device-specific radio firmware must already exist on the player.

Recovery uses a bitmap generated from Noto Sans Mono Regular. The raster and the generator are in Y2Linux/tools/update and the OFL notice is in evidence/notices/y2-update. The player runs its built-in Rust layout. The source archive retains upstream skin examples and fonts for development. They are excluded from the installed player themes.
