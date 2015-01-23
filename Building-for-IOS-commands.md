# build all for device
amigomake --all -a armv7 -a arm64 ios -v 8.1

# build for device
amigomake  -a armv7 -a arm64 ios -v 8.1

# clean
amigomake --all -a armv7 -a arm64 clean ios -v 8.1

# build for simulator
amigomake --all  -a i386  ios -v 8.1