---
name: arch-linux-pkgbuilds-variants
description: |
  Guidelines and workflows for creating, updating, and synchronizing Arch Linux PKGBUILDs
  and their cross-compilation/compatibility variants (static-compat, android-*, mingw-w64-*).
triggers:
  - "PKGBUILD"
  - "pkgbuild"
  - "static-compat"
  - "android-aarch64"
  - "android-x86-64"
  - "mingw-w64"
  - "arch-packages"
---

# Arch Linux PKGBUILD Variants

Guidelines for maintaining the custom PKGBUILDs repository and creating cross-compilation and compatibility variants (`static-compat`, `android-*`, `mingw-w64-*`).

## Environment and Repository Locations

Before performing any packaging tasks, verify the following environment variables:

| Variable | Description | Typical Path |
| :--- | :--- | :--- |
| `PROJECTS` | Root directory of development projects |
| `ARCH_PKGS_DIR` | Upstream/official Arch Linux package checkouts (blueprints) |
| `PATH_REPO_OWNSTUFF` | Custom binary repository containing packages built from this repo |
| `PATH_REPO_OFFICIAL` | Binary repository/cache for official Arch packages |

**Rule**: If any of `$PROJECTS`, `$ARCH_PKGS_DIR`, or the PKGBUILD repository at `"$PROJECTS/pkgbuilds"` are not set or inaccessible, abort and report the missing configuration to the user.

### Inspecting Existing Binary Packages
- To inspect available custom packages and version naming:
  Check `$PATH_REPO_OWNSTUFF/x86_64` (or other target architectures).
- To inspect official packages, sonames, or dependencies:
  Check `$PATH_REPO_OFFICIAL/x86_64` or query locally with `pacman -Qo`, `pacman -Qi`, and `pacman -Si`.

## Workflow: Creating a New Variant

1. **Locate the Blueprint**:
   Find the official Arch package under `"$ARCH_PKGS_DIR/<pkgname>/PKGBUILD"` to use as the base for version, source URLs, checksums (`b2sums` / `sha256sums`), and core compile flags.
2. **Consult Reference Variants in `"$PROJECTS/pkgbuilds"`**:
   Examine existing packages using the same build system to replicate conventions:
   - **CMake**: `re2` (`re2/static-compat`, `re2/android-aarch64`) or `pugixml`
   - **Meson**: `harfbuzz` (`harfbuzz/static-compat`, `harfbuzz/android-aarch64`)
   - **Autotools**: `sqlite` (`sqlite/static-compat`, `sqlite/android-aarch64`) or `cppunit`, `libiconv`
3. **Draft the Primary Variant**:
   For Android, always start with `android-aarch64`. For static compatibility, use `static-compat`.
4. **Synchronize Sibling Variants**:
   Use synchronization tools (see below) or duplicate and adjust arch-specific variables.
5. **Syntax Validation**:
   Validate with `bash -n PKGBUILD`. **Do not attempt to build or run `makepkg` directly** (see [Build Execution](#build-execution)).

---

## Variant Conventions

### 1. `static-compat` (Static Linux Compatibility Builds)
- **Package Name**: `static-compat-<pkgname>`
- **Architecture**: `arch=('x86_64')`
- **Dependencies**: Depend on `static-compat-*` prefixed packages.
- **Environment**:
  - Source `static-compat-environment` in `build()`, `check()`, and `package()`.
  - Use `static-compat-cmake`, `static-compat-meson`, or `static-compat-configure`.
  - For libraries, build static libraries (`-DBUILD_SHARED_LIBS=OFF`, `--default-library=static`, etc.).
  - For binaries, link with `-static-libgcc -static-libstdc++`.

### 2. `android-*` (Android Cross-Compilation)
- **Package Name**: `android-$_arch-<pkgname>`
- **Architecture**: `arch=('any')` (cross-compiled packages that do not contain host binaries must use `any`).
- **Parametrization**:
  Always parametrize architecture-specific strings using `_arch=aarch64` (or `_android_arch=aarch64`):
  ```bash
  _arch=aarch64
  pkgname=android-$_arch-foo
  pkgdesc="Foo library (Android, $_arch)"
  ```
- **Environment & Tools**:
  - Source `android-env ${_arch}` in `build()` and `package()`.
  - Invoke `android-$_arch-cmake`, `android-${_arch}-meson`, or `android-${_arch}-configure`.
  - Build both shared (`.so`) and static (`.a`) libraries if possible.
  - Strip libraries in `package()` using `${ANDROID_STRIP}`:
    ```bash
    ${ANDROID_STRIP} -g --strip-unneeded "${pkgdir}/${ANDROID_PREFIX_LIB}"/*.so
    ${ANDROID_STRIP} -g "${pkgdir}/${ANDROID_PREFIX_LIB}"/*.a
    ```
  - Clean up share directories not needed on target: `rm -rf "${pkgdir}/${ANDROID_PREFIX_SHARE}"`.
- **Options**:
  Include `options=(!strip !buildflags !libtool staticlibs !emptydirs)`.
- **Common Android Dependencies**:
  - `makedepends`: `'android-ndk'`, `'android-cmake'` (or meson/configure).
  - If Java classes or Android framework APIs are needed at build time: `'android-platform'`, `'android-sdk-build-tools'`, `'java-environment-openjdk=21'`.
  - Minimum API level: When using NDK APIs introduced in newer Android versions (e.g., AMidi in API 29), set e.g. `export ANDROID_MINIMUM_PLATFORM=29` before sourcing `android-env`.

#### Synchronizing Android Variants
`android-aarch64` is the primary variant. Once `android-aarch64` is complete:
- Run the synchronization script from `"$PROJECTS/pkgbuilds"`:
  ```bash
  ./devel/sync-android-variants.sh <pkgname>
  ```
  This automatically propagates changes from `android-aarch64` to `android-armv7a-eabi`, `android-x86`, and `android-x86-64` while preserving architecture-specific variables (`_arch`, compiler flags, etc.).
- Make sure that architecture-specific variables in the synchronized variants are correct/updated.

### 3. `mingw-w64-*` (Windows Cross-Compilation)
- **Package Name**: `mingw-w64-<pkgname>` (or `mingw-w64-<pkgname>-qt6`)
- **Architecture**: `arch=('any')`
- **Build Configurations**:
  Support building both shared and static configurations by looping over `_configurations=('shared' 'static')` and `_architectures=(${MINGW_W64_ARCHS:-x86_64-w64-mingw32})`.
- **Tooling**:
  - Use `${_arch}-cmake` and `${_arch}-cmake-static`.
  - For CMake projects, use `install-mingw-w64-strip` target when `ENABLE_TARGETS_FOR_MINGW64_CROSS_PACKAGING` is enabled.

---

## Soname Dependencies for Native Packages (`default` & `git`)

For regular Arch packages (e.g., `default` or `git` variants):
- Put regular package dependencies in top-level `depends=(...)`.
- Dynamically append **soname dependencies** inside `package()` using `depends+=(...)`:
  ```bash
  package() {
      depends+=(
          'libc++utilities.so'
          'libqtutilities.so'
          'libasound.so'
          'libfreetype.so'
          'libharfbuzz.so'
      )
      DESTDIR="${pkgdir}" cmake --install build
  }
  ```
- Verify sonames provided by upstream packages with:
  ```bash
  LC_ALL=C pacman -Qi <pkg> | grep Provides
  ```

---

## Java & Android App Deployment (`androiddeployqt`)

- **Do NOT install generic Java files into `${ANDROID_PREFIX}/src/android/java/src/`**:
  Qt's default Gradle template includes `qtAndroidDir + '/src'` unconditionally in `java.srcDirs`. Any Java class placed there will be compiled and bundled into **every single app** built against that Qt prefix.
- **Packaging Library Java Code via JAR + Dependencies XML**:
  To modularly provide Java classes only to apps that link against a native library:
  1. Compile the Java source files into a JAR:
     ```bash
     javac -source 8 -target 8 -cp "${ANDROID_SDK_JAR}" -d build-java <sources>...
     jar cf build-java/<libname>.jar -C build-java <package-dir>
     ```
  2. Install the JAR to `${pkgdir}/${ANDROID_PREFIX}/jar/<libname>.jar`.
  3. Install a dependency descriptor to `${pkgdir}/${ANDROID_PREFIX}/lib/<libname>-android-dependencies.xml`:
     ```xml
     <rules>
       <dependencies>
         <lib name="<libname>">
           <depends>
             <jar bundling="1" file="jar/<libname>.jar"/>
           </depends>
         </lib>
       </dependencies>
     </rules>
     ```
  4. `androiddeployqt` will read this XML file whenever an application links against `lib<libname>.so` and automatically copy the JAR into the app's `libs/` directory for `d8` to dex.

---

## Build Execution

**Do NOT test or build packages with `makepkg` directly.**
The agent runs in a sandboxed environment where container namespaces, fakeroot, and SDK/security paths may be restricted. 
- Validate PKGBUILD syntax with `bash -n PKGBUILD`.
- Leave package building and testing to the user.
