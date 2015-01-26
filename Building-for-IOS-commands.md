# Introduction
When building for a new arquitecture always CLEAN before.

# Build all for device
amigomake --all -a armv7 -a arm64 ios -v 8.1

# Build for device
amigomake  -a armv7 -a arm64 ios -v 8.1

# Clean all
amigomake --all -a armv7 -a arm64 clean ios -v 8.1

# Build for simulator
amigomake --all  -a i386  ios -v 8.1

# Clean for simulator
amigomake --all -a i386 clean ios -v 8.1
