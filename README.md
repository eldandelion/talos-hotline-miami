# talos-hotline-miami

> **Moved and archived.** This wrapper now lives in the
> [talos-ports](https://github.com/eldandelion/talos-ports) monorepo as
> [`ports/hotline-miami`](https://github.com/eldandelion/talos-ports/tree/main/ports/hotline-miami),
> which shares the build tooling and CI across all Talos game ports. Please open issues and
> pull requests there. The content below is kept for historical reference.

Game-specific [Talos](https://github.com/eldandelion/talos) wrapper for running the 32-bit Android (`armeabi-v7a`) port of **Hotline Miami** (`com.devolver.hlm1`, v1.61) natively on ARM Linux handhelds such as the **Anbernic RG351P (ArkOS / KMSDRM + Mali-G31 GBM)**.

> **No copyrighted game assets are included in this repository.** You must supply your own legal APK.

## Prerequisites

1. A copy of `Hotline Miami` Android APK (`com.devolver.hlm1` v1.61 `armeabi-v7a`, with bundled `assets/o` cache).
2. Local `talos` checkout (via `-DTALOS_DIR=/path/to/talos`, `third_party/talos`, or automatic `FetchContent`) and the 32-bit `armhf` Debian 10 Buster Docker toolchain (`shadowgun-armhf-buster`).

## 1. Prepare Runtime Assets

Extract the ARMv7 shared libraries, small APK assets, and `main.1.com.devolver.hlm1.obb` into `./runtime/`:

```sh
./scripts/prepare_runtime.sh /path/to/Hotline+Miami.apk ./runtime
```

This creates:
- `./runtime/lib/{libfmodex.so,libAmazonGamesJni.so,libTestSuite.so}`
- `./runtime/assets/{loading.png,circle.png,circle2.png,circleshader.fsh}`
- `./runtime/obb/main.1.com.devolver.hlm1.obb`

## 2. Build (`armhf` Docker)

```sh
docker run --rm --platform linux/arm/v7 \
  -v /path/to/talos-hotline-miami:/work \
  -v /path/to/talos:/talos \
  -w /work shadowgun-armhf-buster \
  bash -c 'cmake -B build-armhf -DCMAKE_BUILD_TYPE=Release -DTALOS_DIR=/talos && cmake --build build-armhf -j 4'
```

## 3. Verify in Docker

### M1 ELF Relocation & Symbol Audit
```sh
docker run --rm --platform linux/arm/v7 -v "$PWD":/work -w /work shadowgun-armhf-buster \
  ./build-armhf/hotline-miami-loader --m1-only ./runtime/lib
```

### M5 Offscreen Render, Audio & Input Integration Test
```sh
docker run --rm --platform linux/arm/v7 -v "$PWD":/work -w /work shadowgun-armhf-buster \
  bash -c 'HLM_RUNTIME_DIR=/work/runtime ./build-armhf/hlm_integration_tests'
```

## 4. Controls (`ShieldPortable` Profile)

- **Left Stick / D-Pad**: Move
- **Right Stick**: Aim
- **R1 / R2**: Attack / Shoot
- **L1 / L2**: Pickup / Throw / Aim Far
- **X / R3**: Lock-On
- **A**: Execute / Confirm / Restart
- **B / Select**: Drop Shield / Back
- **Start**: Pause (`AKEYCODE_MENU`)

## 5. Deploy & Launch on RG351P (ArkOS)

Copy `build-armhf/hotline-miami-loader`, `runtime/`, and `scripts/HotlineMiami.sh` onto the handheld and run `./HotlineMiami.sh` (or `./scripts/launch_rg351p.sh` from a repo checkout). See [docs/PORTING_PLAN.md](docs/PORTING_PLAN.md) for architectural details.
