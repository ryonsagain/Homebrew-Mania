# Building

Baseline 0168 / 1.21 / RHYM00168. Obtain the private Master Development Kit separately. Linux x86-64, Bash, GNU make, unzip, sed, coreutils and compatible glibc/system libraries required. Clang/LLD 17, OpenOrbis and FFmpeg are bundled in the kit.

```sh
sha256sum -c SHA256SUMS
bash Scripts/build.sh verify
bash Scripts/build.sh restore
bash Scripts/build.sh all
```

Individual stages: compile, link, package. Use HM_WORKSPACE to isolate revisions. JOBS defaults to 4. Header changes require rebuilding affected objects. Host build verification does not establish hardware compatibility.
