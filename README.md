# LibrePods Fork (private build repo)

Private build repo for Deep's no-root LibrePods fork (Galaxy S25 Ultra).
Base: librepods-org/librepods `android/rewrite` @ 62216190dcccfea976b1014b362d89d24667c5c1 (GPL-3.0).
`fork.patch` carries all fork changes; CI clones upstream, applies the patch, builds the unsigned FOSS release APK.
Signing happens locally so the signing key never leaves Deep's machine.
