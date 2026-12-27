# Rusty Play native release

The native release workflow builds Windows and Android from a checksum-pinned reviewed source archive. It publishes a development prerelease only after both native builds, tests, and artifact checks pass. Do not change signing keys between production Android updates. Never commit signing credentials.
