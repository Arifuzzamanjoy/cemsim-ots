# DuoSim — AI plant design and process simulation

[![CI](https://github.com/Arifuzzamanjoy/cemsim-ots/actions/workflows/ci.yml/badge.svg)](https://github.com/Arifuzzamanjoy/cemsim-ots/actions/workflows/ci.yml)
[![CodeQL](https://github.com/Arifuzzamanjoy/cemsim-ots/actions/workflows/codeql.yml/badge.svg)](https://github.com/Arifuzzamanjoy/cemsim-ots/actions/workflows/codeql.yml)
[![Nightly validation](https://github.com/Arifuzzamanjoy/cemsim-ots/actions/workflows/nightly.yml/badge.svg)](https://github.com/Arifuzzamanjoy/cemsim-ots/actions/workflows/nightly.yml)
[![Python 3.11–3.14](https://img.shields.io/badge/python-3.11%E2%80%933.14-blue)](pyproject.toml)
[![License: Apache 2.0](https://img.shields.io/badge/license-Apache--2.0-green)](LICENSE)
[![Ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)

DuoSim turns **text, reference images or CAD files** into verified 3-D plant models, and runs **first-principles
process simulators** for design review and operator training. It is packaged as a commercial SaaS with accounts,
organisations, credits, Stripe billing, an admin console, API keys, webhooks and bring-your-own model keys
(**[docs/SAAS.md](docs/SAAS.md)**). Its design agent plans, retrieves equipment patterns, critiques and repairs
geometry, and checks the result in the CAD kernel and with a vision model (**[docs/AGENT.md](docs/AGENT.md)**).

![DuoSim landing page](docs/images/saas_landing.png)

The flagship simulator is an operator training simulator (OTS) for the pyro-processing line of a cement plant, in
the spirit of commercial systems such as KHD Simulex®. It combines:

- **Process model:** a first-principles dynamic model of a 3000 t/d kiln line (5-stage
  preheater + calciner, rotary kiln, grate cooler, draught system). It conserves mass and
  energy by construction, and a test proves it.
- **Operator HMI:** a DCS-style browser interface with process mimics, faceplates, group
  start/stop sequences, interlocks, ISA-18.2 alarms and trends.
- **Trainer station:** 19 disturbances and failures, saved plant states (filesets), an event
  table, lab samples, performance scoring and a heat balance.
- **Live 3-D plant:** a to-scale three.js view (geometry designed in FreeCAD) animated by the
  live model; FreeCAD is not needed at runtime.
- **FreeCAD link (validated against real FreeCAD):** the live model can be mirrored into FreeCAD through the
  [FreeCAD-MCP](https://github.com/neka-nat/freecad-mcp) addon, and the same FreeCAD can be driven by any
  MCP client. 59 real-FreeCAD tests, no mocks: **[docs/FREECAD_INTEGRATION.md](docs/FREECAD_INTEGRATION.md)**.
- **Studio (`/app`):** describe equipment in words, drop photos or sketches, or import STEP / FCStd / STL / OBJ / DXF
  (IGES / BREP with a FreeCAD worker). The design agent (Gemini, Claude, OpenAI or any OpenAI-compatible model)
  returns a validated spec, then FreeCAD builds it and *measures* the result against the spec (STEP / FCStd / mesh / render).
- **SaaS:** landing page and pricing at `/`, sign-up and sign-in, account (`/account`: billing and credits, team, API keys,
  model providers, webhooks, privacy) and admin console (`/admin`).
- **Platform layer:** simulator plug-ins (cement kiln + a second, water-tank simulator), a scaffold generator,
  tenants / API keys / quotas, Docker deployment: **[docs/PLATFORM.md](docs/PLATFORM.md)**.

Equations, sources and assumptions are in **[docs/MODEL.md](docs/MODEL.md)**. The test
campaign, defects found and their fixes are in **[docs/VALIDATION.md](docs/VALIDATION.md)**.

> Simulex is a registered trademark of KHD Humboldt Wedag. This project is independent and
> not affiliated with or endorsed by KHD.

## Screenshots

### Operator HMI

![Kiln line mimic: preheater, calciner, rotary kiln and grate cooler with live values, gas analysers and production panel](docs/images/hmi_kiln_line.png)
*Kiln line overview: 5-stage preheater, calciner, rotary kiln and grate cooler with live values,
kiln-inlet and preheater-exit gas analysers, faceplates and the production & quality panel.*

| Trends during a disturbance | Kiln profiles & shell scanner |
|---|---|
| ![Trends of burning zone temperature, free lime, kiln drive power and NO after a coal heating value drop](docs/images/hmi_trends.png) | ![Axial gas, bed, brick and shell temperature profiles, shell scanner, cooler and preheater temperatures](docs/images/hmi_kiln_profiles.png) |
| Main-burner coal heating value drops: within 45 minutes the burning zone falls 1450 → 1407 °C, free lime rises from 1.8 to 5.8 % and NO drops from 654 to 216 ppm (the operator's early warning). | Gas / material / brick / shell temperatures along the kiln, shell scanner, cooler and preheater profiles. |

![Trainer station with simulation control, filesets, lab results and the disturbance catalogue](docs/images/hmi_trainer.png)
*Trainer station: speed-up, filesets (saved plant states), lab samples and the disturbance catalogue.*

### Live 3-D plant (`/3d`)

![3-D kiln line with preheater tower, calciner, rotary kiln coloured by the shell scanner, cooler and live value tags](docs/images/plant3d_overview.png)
*The whole line in 3-D, driven by the live model: shell-scanner colours on the rotating kiln,
temperature-tinted cyclones and calciner, stack plume and live value tags.*

| Preheater tower | X-ray kiln view |
|---|---|
| ![Preheater tower close-up with cyclones, risers and calciner](docs/images/plant3d_preheater.png) | ![X-ray view inside the kiln showing the flame and the glowing material bed](docs/images/plant3d_xray_kiln.png) |
| Cyclones with tangential inlets, risers and meal pipes, calciner and gooseneck (geometry designed in FreeCAD). | X-ray mode: flame at the model's flame length and the material bed glowing by its temperature. |

### Design Studio and the FreeCAD link

![Design Studio: prompt, validated spec, FreeCAD-built model in three.js, verification table, FreeCAD render and downloads](docs/images/design_studio.png)
*The Studio (`/app`): the model is built in FreeCAD and every part is checked against the spec (volume, position, solid validity).*

![Simulators tab: the cement kiln line as the flagship demo next to a water-tank plug-in, with a generic live console showing its tags and commands](docs/images/studio_simulators.png)
*Simulators tab: the cement kiln line (flagship demo, operator HMI at `/hmi`) beside other plug-ins, each with a live console built from its manifest.*

| Generated by Gemini from one sentence | The live kiln model in real FreeCAD, driven by the simulator |
|---|---|
| ![Two-stage cyclone preheater on a steel frame with ID fan and stack, designed from a prompt and verified in FreeCAD](docs/images/design_gemini_preheater.png) | ![Kiln line in FreeCAD with shell-scanner colours pushed from the running simulator](docs/images/freecad_live_kiln.png) |

## Quick start

```bash
git clone https://github.com/Arifuzzamanjoy/cemsim-ots && cd cemsim-ots
uv sync                                   # or: pip install -e .
uv run duosim --port 8000                 # http://localhost:8000 = landing page; Studio at /app, operator HMI at /hmi
```

Open http://localhost:8000/hmi for the operator HMI, then the **3D plant ↗** button (or /3d).

The calibrated filesets `data/snapshots/nominal.json` (steady operation) and `hot_standby.json`
(kiln on low fire, no feed) are included. Filesets saved from the HMI go to `.duosim/snapshots/`
(git-ignored; set `DUOSIM_SNAPSHOT_DIR` to move it) and shadow a shipped one of the same name.
After changing model parameters, re-settle the shipped ones:

```bash
.venv/bin/python scripts/calibrate.py 10 nominal nominal   # closed loops + "expert operator" to steady state
.venv/bin/python scripts/make_scenarios.py                  # re-derive nominal + hot_standby
.venv/bin/python scripts/scenario_check.py cyclone          # upset responses: lhv | cyclone | idtrip | rpm
```

### Live 3-D plant (no FreeCAD needed)

Press **3D plant ↗** in the HMI footer or side bar, or open http://localhost:8000/3d. The page
is a three.js scene of the whole kiln line, driven by the same live data stream as the HMI:

- **Kiln:** the shell is painted in shell-scanner colours and the kiln turns at the real
  kiln speed.
- **Preheater:** cyclones and the calciner are tinted by their temperatures.
- **X-ray view:** shows the flame (with the model's flame length) and the glowing material
  bed inside the kiln.
- **Cooler:** the clinker bed shows the real bed depth and glows by temperature.
- **Equipment:** fan and drive lamps show run/fault status, and the stack plume follows the
  ID fan.
- **Operator tools:** value tags, camera presets, and click-on-equipment live data.

The geometry was designed in FreeCAD (`tools/freecad/build_plant3d.py`, 149 parts, zero clashes
by an automatic clash check) and exported to `duosim/web/assets/plant3d.json` (~200 kB gzip).
three.js is bundled under `duosim/web/vendor` (MIT), so there is no CDN and no FreeCAD at
runtime. To change the design, re-run the script inside FreeCAD (e.g. via the FreeCAD MCP):

```python
exec(open(r"C:\Users\Public\duosim\build_plant3d.py").read())
build()
print(clashes())
export_json(r"C:\Users\Public\duosim\plant3d.json")  # then copy to duosim/web/assets/
```

### FreeCAD link, Design Studio and platform

```bash
python -m duosim.freecad_worker start --port 9875            # real FreeCAD on a virtual display + the addon
export FREECAD_MCP_TOKEN=$(cat .duosim/freecad-worker/9875/rpc_token)
echo "GEMINI_API_KEY=..." > .env                             # git-ignored; or ANTHROPIC_API_KEY (uv sync --extra ai)
uv run duosim --freecad 127.0.0.1:9875                       # HMI "FreeCAD 3D" buttons now drive that worker
DUOSIM_PUBLIC_DEMO=1 ...                                      # anonymous visitors, small shared caps (or keys: python -m duosim.platform keys create --workspace me)
```

Then open `/app` (the Studio; `/hmi` is the cement operator demo). Health of the link at any time: `GET /api/freecad/health?deep=true`.
Tests against the real programs: `DUOSIM_FREECAD=/path/to/freecad uv run pytest -m freecad tests/integration`.

## What is simulated

| Simulex component | DuoSim |
|---|---|
| Unit models (Simulink: RaM, PrH, CaT, RKi, CC, CeM, CoM) | Python: `units/preheater.py` (PrH + CaT), `units/kiln.py` (RKi), `units/cooler.py` (CC), `units/draught.py`; raw, coal and cement mills not yet |
| PLC logic: group sequences, interlocks | `control.py` + `sim.py` (drives, groups with permissives/purge, trips) |
| WinCC OA managers / tag DB | `sim.Simulator` (fixed-step scan) + FastAPI/WebSocket server |
| DCS screens, setpoints, trends, alarms | `web/` (mimics, faceplates S/C, trends, ISA-18.2 alarms) |
| Trainer: model selection, disturbances, parameters | Trainer screen: 19 disturbances/failures, raw-mix and fuel attributes |
| Event tracking (table of events) | Events screen: every operator, trainer and interlock action |
| Performance evaluation | Scoring screen: weighted criteria (band / average / max / min / IAE) |
| Load/save filesets, acceleration 1–50 cycles/s | Trainer screen and footer |
| Heat balance | Heat balance screen (kJ/kg clinker by loss channel) |

## Development and CI

```bash
uv sync --group dev --group e2e && uv run pre-commit install
uv run ruff check . && uv run ruff format --check .
uv run pytest                                          # physics, plant, regressions
uv run playwright install chromium && bash scripts/ci_e2e.sh   # browser end-to-end
```

| Workflow | What it checks |
|---|---|
| **CI** (every push / PR) | ruff lint + format, pre-commit hygiene · pytest on Python 3.11–3.14 (Linux) and 3.13 (Windows, macOS) with coverage · minimum dependency versions · browser end-to-end in headless Chromium (HMI click-through, mimic layout, HiDPI charts, 3-D WebGL page, API hardening, FreeCAD bridge against a mock) · `pip-audit` · wheel build |
| **FreeCAD integration** (nightly / on demand / PRs touching it) | real FreeCAD 1.1 GUI + vendored addon + upstream `freecad-mcp`: connection and security, MCP server, live-model read-back, design pipeline, fault injection |
| **CD** (push to `main`, or manual = rollback) | waits for CI to be green on that commit, then deploys over a restricted SSH key with a test gate, health check and automatic rollback: [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) |
| **CodeQL** (push / PR / weekly) | security & quality analysis of Python, JavaScript and the workflows |
| **Nightly validation** | robustness sweep of all disturbances at their extremes (conservation, NaN, bounds, solver convergence) · start-up from hot standby to full production · controlled shutdown |
| **Dependabot** | weekly updates for `uv.lock` and GitHub Actions |

The tests cover:

- NIST cp reproduction
- reaction enthalpies and theoretical heat of clinker formation
- LHV release and adiabatic flame temperature
- Bogue consistency and elemental balances
- plant-wide mass (< 10⁻⁵) and energy (< 0.3 % of fuel) closure
- draught design point and response directions
- interlocks and burner purge sequence
- snapshot determinism
- regression tests for every defect in `docs/VALIDATION.md`

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Layout

```
duosim/thermo.py      species data, absolute enthalpies, melt
duosim/chemistry.py   raw mix, kinetics, Bogue
duosim/fuels.py       coal definition, combustion
duosim/units/         kiln, preheater+calciner, cooler, draught
duosim/plant.py       unit coupling, KPIs, heat balance, conservation accounting
duosim/control.py     drives, groups, PID, alarms
duosim/sim.py         simulator scan, commands, snapshots, trends
duosim/trainer.py     disturbances, scoring, event log, lab
duosim/server.py      FastAPI + WebSocket
duosim/fileset.py     portable JSON filesets (saved states)
duosim/web/           landing, auth, account, admin, Studio, HMI (vanilla JS/SVG), 3-D page (three.js, vendored)
duosim/freecad_bridge.py  FreeCAD RPC client (auth, handshake, diagnose) + the live kiln model
duosim/freecad_worker.py  starts a real FreeCAD (Xvfb) with the addon, token and port
duosim/design/        spec DSL, LLM providers, design agent, critic, templates, image input, CAD import, FreeCAD builder
duosim/platform/      tenants/API keys, simulator plug-in registry, scaffold, built-in plug-ins, operator CLI
duosim/saas/          accounts, sessions, organisations, credits, plans, billing, vault, webhooks, audit
duosim/api_design.py, api_platform.py, api_saas.py, pages.py   HTTP APIs and pages of the above
third_party/          vendored freecad-mcp addon (MIT, pinned)
deploy/, docker-compose.yml   FreeCAD worker + app images
scripts/              calibration, scenarios, CI end-to-end runner
tests/                pytest suites; tests/validation: browser e2e, robustness, operating sequences
tools/freecad/        FreeCAD design script of the 3-D plant
.github/              CI, CodeQL, nightly validation, Dependabot, templates
```
