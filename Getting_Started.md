# Getting Started

A2B is an iOS app that plans walking routes indoors and outdoors on North Campus. All route search runs on the phone. The back end has two parts:

1. **Map pipeline** (Python, runs offline). It turns floors traced in QGIS into one SQLite map package. The app ships with a copy of that package.
2. **Preference proxy** (a Cloudflare Worker). It passes a typed preference such as "keep me indoors" to a language model and returns a route preset.

**To build and run the app you only need a Mac with Xcode.** The map package is committed under `app/RouteFinder/Sources/MapStore/Resources/`, and the app's build settings already point at our deployed proxy. You only need the sections after [Build and run the app](#build-and-run-the-app) if you want to rebuild the map, run the routing tests, or deploy your own proxy.

---

## Third-party dependencies

The app pulls in no third-party Swift packages. Everything it imports is either an Apple framework or our own local package, `app/RouteFinder`. The tables below list everything the project uses directly. Packages that get installed along with these are not listed.

### Front end (iOS app)

| Dependency | Used for | Install |
|---|---|---|
| Xcode 26 (Swift 6.2+, iOS 26 SDK and Simulator) | IDE, build, simulator, Swift Package Manager | [Xcode on the Mac App Store](https://apps.apple.com/us/app/xcode/id497799835) |
| SwiftUI, Observation | All screens and app state | Part of the iOS SDK |
| SwiftData | Saving the active trip so it is restored when the app reopens | Part of the iOS SDK |
| CoreLocation | GPS fixes for outdoor guidance | Part of the iOS SDK |
| UIKit | Floor-plan image drawing and haptics | Part of the iOS SDK |
| SQLite3 (system library) | Reading the bundled map package | Part of the iOS SDK |
| CryptoKit | Checksumming the map package and fingerprinting routes | Part of the iOS SDK |
| Synchronization | Thread-safe shared state in the routing package | Part of the iOS SDK |
| Swift Testing | App and `RouteFinder` package tests | Comes with Xcode |

### Back end: map pipeline (`tools/convert`, `tools/qgis`, `tools/gpx`)

All Python packages come from one pinned conda environment, `tools/convert/environment.yml`. The versions are pinned exactly because every number in the map checksum comes from these libraries, and two laptops must produce the same package byte for byte.

| Dependency | Version | Used for | Install |
|---|---|---|---|
| Miniforge (conda) | latest | Creates the `a2b` environment | [Miniforge install instructions](https://github.com/conda-forge/miniforge#install) |
| Python | 3.14 | Converter, QGIS project scripts, GPX tool | Installed by `environment.yml` |
| GDAL / OGR | 3.13.3 | Reading the GeoPackage files traced in QGIS | Installed by `environment.yml` ([conda instructions](https://gdal.org/en/stable/download.html#conda)) |
| GEOS | 3.14.1 | Geometry engine under Shapely | Installed by `environment.yml` ([install instructions](https://libgeos.org/usage/install/)) |
| Shapely | 2.2.0 | Splitting hallways, snapping points to lines, measuring lengths | Installed by `environment.yml` ([installation](https://shapely.readthedocs.io/en/stable/installation.html)) |
| NumPy | 2.5.4 | Floor-plan alignment offsets | Installed by `environment.yml` ([installation](https://numpy.org/install/)) |
| PROJ | 9.9.0 | Coordinate transforms under pyproj | Installed by `environment.yml` ([installation](https://proj.org/en/stable/install.html)) |
| pyproj | 3.8.0 | Converting UTM 17N to latitude and longitude for entrances and GPX tracks | Installed by `environment.yml` ([installation](https://pyproj4.github.io/pyproj/stable/installation.html)) |
| pytest | ΓëÑ 8 | Converter tests | Installed by `environment.yml` ([getting started](https://docs.pytest.org/en/stable/getting-started.html)) |
| QGIS (LTR) | current LTR | Tracing floor plans and outdoor walkways into `map/gpkg/*.gpkg`. Only needed to edit the map. | [QGIS download and install](https://qgis.org/download/) |

### Back end: preference proxy (`tools/preference-proxy`)

| Dependency | Used for | Install / setup |
|---|---|---|
| Node.js (current LTS) | Runs Wrangler and the proxy's tests (`node --test`) | [Node.js download](https://nodejs.org/en/download) |
| Cloudflare Workers + Durable Objects (SQLite) | Hosts the stateless proxy. A Durable Object remembers which language model provider is cooling down after an error. | [Workers get-started guide](https://developers.cloudflare.com/workers/get-started/guide/) |
| Wrangler (Cloudflare CLI) | Local dev, secrets, deploy | [Install Wrangler](https://developers.cloudflare.com/workers/wrangler/install-and-update/) |
| OpenRouter API (default provider, `openrouter/free` model) | Turns a typed preference into a preset | [OpenRouter quickstart](https://openrouter.ai/docs/quickstart) ┬╖ [create a key](https://openrouter.ai/settings/keys) |
| Groq API (optional fallback) | Same, `openai/gpt-oss-20b` | [Groq quickstart](https://console.groq.com/docs/quickstart) |
| Cerebras API (optional fallback) | Same, `qwen-3.8-27b` | [Cerebras quickstart](https://inference-docs.cerebras.ai/quickstart) |

### External APIs called by the app

| API | Used for | Setup |
|---|---|---|
| National Weather Service API (`api.weather.gov`, station KARB) | Current Ann Arbor weather for rain-aware route ranking | None: no key is needed. The app sends the `User-Agent` header the NWS requires ([API docs](https://www.weather.gov/documentation/services-web-api)). |
| A2B preference proxy | Interpreting typed route preferences | Already set in `app/A2B/A2B.xcconfig` (`A2B_PREFERENCE_PROXY_URL`). To use your own, see [Deploy your own preference proxy](#optional-deploy-your-own-preference-proxy). |

### CI

| Tool | Used for |
|---|---|
| GitHub Actions (`.github/workflows/map.yml`, `route.yml`) | `map`: runs the converter tests, builds the package, and checks that two builds match, on every push that touches the map. `route`: runs the `RouteFinder` tests on macOS for pull requests to `master`. |
| [setup-miniconda](https://github.com/conda-incubator/setup-miniconda#usage) | Creates the `a2b` environment on CI runners |

---

## Build and run the app

**Requirements:** a Mac with Xcode 26 and an iOS 26 Simulator. To run on a phone you also need an Apple ID (a free one works).

1. Clone the repository:
   ```bash
   git clone https://github.com/lei-json/a2b.git
   cd a2b
   ```
2. Open `app/A2B/A2B.xcodeproj` in Xcode. The project links the local Swift package `app/RouteFinder` (libraries `MapStore` and `RouteFinder`), so nothing is downloaded.
3. Choose the **A2B** scheme and an iPhone simulator, then press **Run** (ΓîÿR). No signing setup is needed for the simulator.

### Run on an iPhone

1. Copy the signing template. The copy is gitignored:
   ```bash
   cp app/A2B/Signing.example.xcconfig app/A2B/Signing.xcconfig
   ```
2. In `Signing.xcconfig`, set `DEVELOPMENT_TEAM` to your team ID (Xcode ΓåÆ Settings ΓåÆ Accounts) and `PRODUCT_BUNDLE_IDENTIFIER` to a unique ID such as `edu.umich.a2b.<yourname>`. Free Apple IDs can't share a bundle ID.
3. Choose your phone as the run destination and press **Run**. When the app asks, allow location access ("While Using the App").

### Launch arguments (demo and testing)

These are in the scheme (Product ΓåÆ Scheme ΓåÆ Edit Scheme ΓåÆ Run ΓåÆ Arguments). All are off by default.

| Argument | Effect |
|---|---|
| `--start 276339.9,4685831.3` | Fixes the starting position (UTM 17N metres) instead of using GPS, for testing indoors |
| `--rain` | Replaces the live NWS reading with moderate rain, so rain-aware ranking can be demonstrated in any weather |
| `--log-walk` | Records GPS fixes to a JSON Lines file, so a real walk can be replayed later (see below) |

To replay a walk in the Simulator, convert a `--log-walk` file to GPX:
```bash
conda run -n a2b python tools/gpx/walk_to_gpx.py walk.jsonl app/A2B/MainTrip.gpx
```
then choose **Debug ΓåÆ Simulate Location ΓåÆ MainTrip** while the app is running.

---

## Back end setup

You only need this section to change the map, run the routing tests, or host your own proxy.

### 1. Create the map pipeline environment

1. Install Miniforge by following the [Miniforge install instructions](https://github.com/conda-forge/miniforge#install).
2. Create the pinned environment from the repository root ([conda: creating an environment from a file](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#creating-an-environment-from-an-environment-yml-file)):
   ```bash
   conda env create -f tools/convert/environment.yml     # creates the environment "a2b"
   ```
3. Check the setup:
   ```bash
   cd tools/convert
   conda run -n a2b python -m pytest -q
   ```

### 2. Rebuild the map package

**Close QGIS first.** While QGIS has a GeoPackage open, recent edits are held in a `*.gpkg-wal` side file that the converter can't see, so it would build from old data.

```bash
cd tools/convert
conda run -n a2b python -m a2b_convert validate   # checks every traced feature, reports all problems
conda run -n a2b python -m a2b_convert build      # -> build/a2b_map.sqlite + build/floorplans/
cd ../..
app/RouteFinder/sync_map_assets.sh                # copies the new package into the app bundle
```

Rebuild the app in Xcode to pick up the new map. To change the map itself, open `map/a2b_tracing.qgz` in QGIS. The helper scripts set up the QGIS project and floor files. Run them with QGIS closed:

```bash
conda run -n a2b python tools/qgis/project.py setup        # load every floor in map/floors.csv
conda run -n a2b python tools/qgis/project.py focus EECS 2 # move a floor into the build before tracing it
conda run -n a2b python tools/qgis/new_floor.py BBB 1      # create a new floor GeoPackage from the template
```

The tracing rules and converter design are in [`tools/convert/README.md`](https://github.com/lei-json/a2b/blob/master/tools/convert/README.md).

### 3. Run the routing tests (`RouteFinder` package)

The build output in `build/` is never committed, so the tests read their data from environment variables. If a file is missing, the test fails instead of being skipped. Run these from the repository root on a Mac:

```bash
conda activate a2b
cd tools/convert
python -m a2b_convert build
PYTHONPATH=.:tests python -m fixtures.make_fixtures multi_floor /tmp/a2b/fixture

export A2B_PACKAGE=$PWD/../../build/a2b_map.sqlite
export A2B_FIXTURE=/tmp/a2b/fixture/build/a2b_map.sqlite
export A2B_EXPECTED_PACKAGE=/tmp/a2b/expected_package.csv
export A2B_EXPECTED_FIXTURE=/tmp/a2b/expected_fixture.csv
export A2B_EXPECTED_CONSTRAINED=/tmp/a2b/constrained

python -m a2b_convert oracle "$A2B_PACKAGE" "$A2B_EXPECTED_PACKAGE"
python -m a2b_convert oracle "$A2B_FIXTURE" "$A2B_EXPECTED_FIXTURE"
mkdir -p "$A2B_EXPECTED_CONSTRAINED"
for sf in 0 1; do for w in none 0.9; do for e in none DOW-ELEV-1; do
  args=(); [ $sf = 1 ] && args+=(--step-free); [ $w != none ] && args+=(--min-width $w); [ $e != none ] && args+=(--exclude-vlink $e)
  python -m a2b_convert oracle "$A2B_FIXTURE" "$A2B_EXPECTED_CONSTRAINED/constrained_${sf}_${w}_${e}.csv" "${args[@]}"
done; done; done

cd ../../app/RouteFinder
swift test -c release -Xswiftc -enable-testing
```

The release build matters: the all-pairs check takes about 15 s in release and about 6 minutes in debug. Two optional test suites run only when their variables are set:
- `OPENROUTER_API_KEY`: a live smoke test against OpenRouter
- `A2B_PREFERENCE_EVAL_URL`: evaluates a proxy against the fixed set of preference requests. Optional companions are `A2B_PREFERENCE_EVAL_LIMIT` and `A2B_PREFERENCE_EVAL_REPORT`.

### 4. (Optional) Deploy your own preference proxy

The app already uses our deployed proxy. Follow these steps only to host your own. Cloudflare Workers and Durable Objects (SQLite) are both available on the free plan.

1. Install Node.js ([download](https://nodejs.org/en/download)) and create a free Cloudflare account ([Workers get-started guide](https://developers.cloudflare.com/workers/get-started/guide/)).
2. Get an OpenRouter API key ([quickstart](https://openrouter.ai/docs/quickstart)).
3. Run the proxy tests, then log in to Cloudflare ([Wrangler install](https://developers.cloudflare.com/workers/wrangler/install-and-update/)):
   ```bash
   cd tools/preference-proxy
   node --test proxy.test.mjs
   npx wrangler login
   ```
4. Store the key as a Worker secret ([adding secrets](https://developers.cloudflare.com/workers/configuration/secrets/#adding-secrets-to-your-project)). It is never put in the app or the repository:
   ```bash
   npx wrangler secret put OPENROUTER_API_KEY
   # optional fallbacks:
   # npx wrangler secret put GROQ_API_KEY
   # npx wrangler secret put CEREBRAS_API_KEY
   ```
   To use the fallbacks, list them in `PREFERENCE_PROVIDER_POOL` in `wrangler.toml`, for example `"openrouter@2,groq,cerebras"`. Each entry has the form `provider[/model][@weight]`.
5. Deploy. Wrangler bundles the worker together with `app/RouteFinder/Sources/RouteFinder/Resources/preference-contract.json` and creates the Durable Object from the `[[migrations]]` block:
   ```bash
   npx wrangler deploy
   ```
6. Point the app at your Worker by changing this line in `app/A2B/A2B.xcconfig`. The `$()` stops xcconfig from treating `//` as a comment:
   ```
   A2B_PREFERENCE_PROXY_URL = https:/$()/<your-worker>.<your-subdomain>.workers.dev/interpret
   ```

If `A2B_PREFERENCE_PROXY_URL` is empty or the proxy can't be reached, the app still routes normally and only typed preferences are unavailable.
floorplan-extraction (CV) libraries, and any server-side routing engine.