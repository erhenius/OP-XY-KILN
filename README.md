# KILN

> **SDK 2 on main** · [Open-XY SDK 2 · 387f6132](https://github.com/etcetc000/open-xy/commit/387f61321ff725949a370529003f1bffd57339d8) · [SDK 1.46 source](https://github.com/erhenius/OP-XY-KILN/tree/ba2bb3e675e39100e379a7d03b68a511ff6f17d2)
>
> This port covers the stereo processor, gate patterns and display. The return meter still needs a device service. The rider tests inject meter values, so verify its response to a live send before release. A Linux host comparison with the SDK 1.46 reference matched 4,096 audio blocks and 2,048 display frames byte for byte.
>
> Five host tests and the preview passed. The saved-control comparison passed. Hardware validation is pending. Use the linked SDK 1.46 revision for older packages and instructions.

### Check the SDK 2 source

Use the pinned Open-XY checkout in a sibling folder named `open-xy`. From this repository's root, run the following host checks.

```sh
python3.12 ../open-xy/sdk.py test --no-cpu --machine kiln
```

---

**Eight stereo send effects for the Teenage Engineering OP-XY.** Put a kick and a bass on the same send and Collision lets the kick roughen the bass. Put a rimshot over a held chord and Spall catches a piece of the chord, then bends it down into the gap after the hit.

![KILN’s eight landscapes, opening with the red rider jumping as a Spall fracture passes underneath](docs/images/kiln.gif)

KILN runs once on the stereo sum of each send. Tracks feeding FX I interact with one another. A second KILN on FX II gets its own controls, audio history and rider. The image above is rendered from the release display code.

**Earlier SDK 1.42 collection.** The Open-XY 0.0.8 collection for OP-XY OS 1.2.1 includes KILN as `kiln`. A fresh build reproduced the baseline firmware digest. For a standalone build, use this repository’s documented SDK requirements. [Collection build and verification](https://github.com/erhenius/OP-XY-Mic-Trigger/blob/c6eddfa88a5ca1095d13f3c20a773ff55aa68e36/docs/BUILDING.md#sdk-142-collection-build)

The standalone KILN return-meter port for SDK 1.43 passed its host checks and expanded-memory Blackfin link on Windows. Device verification of this layout is pending. [SDK 1.43 changes and checks](https://github.com/erhenius/OP-XY-KILN/pull/1)

## Legacy SDK 1.46 source

**[Download the SDK 1.46 source ZIP](https://github.com/erhenius/OP-XY-KILN/raw/ba2bb3e675e39100e379a7d03b68a511ff6f17d2/release/KILN-SDK1.46.zip)** · [Open-XY v0.0.8.5](https://github.com/etcetc000/open-xy/tree/v0.0.8.5) · OP-XY OS 1.2.1

The host checks passed. The Linux Blackfin development build matched a fresh rebuild. Hardware testing is pending. This package contains source code. Supply your own stock OS for the build.

Use the [return meter patch](integration/sdk-1.46/return-meter.patch) with the pinned SDK. The preview and five host tests passed. The host estimate was about 37,800 instructions per block at the heaviest setting, above the 30,000 guideline. Measure on the device before publishing.

## Play it

Choose KILN on **FX I** or **FX II**, then raise the matching send on an instrument track. **Hold Shift and turn K1** to select a mode. The four encoders edit the controls named in the highlighted row. **Press any encoder** to switch rows. On the alternate row, **K2** blends the processed and dry signal inside KILN.

| Mode | Try it with | Listen for |
| --- | --- | --- |
| Collision | Kick and bass on one send | The grit that appears when the two bands hit the shaper together |
| Transient Space | A dry pluck | Four short reflections spreading its attack across the stereo field |
| Formant | A sustained saw | Accents pushing a resonant vowel forward |
| Stereo Gate | A wide pad | Independent left and right rhythms across sixteen steps |
| Dynamic Dirt | Snare and hats | A sharp edge on the attack with weight underneath |
| Memory Drive | A loud accent followed by quiet notes | The accent changing how the following notes break up |
| Tuned Dirt | A short bass note | Distortion ringing at the root and fifth |
| Spall | A chord and a rimshot | A short stereo fragment peeling away and dropping in pitch |

[Illustrated manual and control reference](docs/MANUAL.md)

## Build the earlier release

**With TE Builder**, import the repository ZIP through **Add machine / Import source**, select KILN 0.2.5 and build your collection with the **4 MiB** profile. The machine bundle declares its meter integration.

**Standalone**, extract the ZIP and run these commands from the folder containing `build.py`. This example uses macOS, Python 3.12 and your own stock OP-XY OS 1.2.1 file. The first command installs the pinned Blackfin tools.

```sh
python3.12 build.py tools
python3.12 build.py build --stock-os "$HOME/Downloads/os.ldr" --out "$HOME/Downloads/kiln-025-build"
```

The standalone firmware includes KILN as its sole custom machine. Use TE Builder for a collection containing your other machines. The release includes the SDK source and both patches. [Build options, offline setup and output files](docs/BUILD.md)

**Release 0.2.5** passed on OP-XY hardware, including the rider response at quiet send levels. [Release notes](docs/RELEASE.md) · [GPL-3.0](LICENSE)
