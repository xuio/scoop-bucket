# xuio Scoop bucket

[Scoop](https://scoop.sh) manifests for [fastspice](https://github.com/xuio/fastspice), a fast
LTspice-compatible SPICE circuit simulator.

```powershell
scoop bucket add xuio https://github.com/xuio/scoop-bucket
scoop install fastspice
```

The manifest installs the prebuilt release binaries (Windows x64 and arm64). x64 builds need a
CPU with AVX2 and FMA (x86-64-v3).
