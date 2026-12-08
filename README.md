# RYUMA — GitHub build starter

Upload these files to the root of your repository, preserving the `.github/workflows/build.yml` path.

Also add your existing, working `Tweak.xm` to the repository root. Do not replace it with a new version unless you intend to update the tweak code.

Before building, replace `REPLACE.WITH.YOUR.APP.BUNDLE.ID` in `RYUMA.plist` with the bundle identifier of an app you own or are authorized to modify.

This is source code, not a compiled dylib. GitHub Actions builds it using a macOS runner and Theos. The output is a Theos tweak build; injection and signing compatibility depend on the target IPA and signing/injection setup.

Only inject into an app you own or have permission to modify.
