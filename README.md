# GWANON — Smart Greenhouse Copilot (Demo)

An interactive, dependency-free browser demo of **GWANON**, the farm-management
copilot being built for **CUCUFARMS**, a young farmer's cucumber (*Cucumis
sativus*) protected-cultivation greenhouse in Boryeong, Chungnam, Korea.

Farmers running plastic-film greenhouses in winter make a dozen climate calls a
day from two numbers on a controller display: temperature and humidity. Both can
look fine while the crop is suffering — leaves below the dew point at night mean
*Botrytis* and downy mildew in the morning, and a vapour-pressure deficit that is
too low means the plant stops transpiring and stops taking up calcium. GWANON
turns those two numbers into the three things a grower actually acts on: **dew
point, VPD, and the condensation margin on the leaf**.

* **Live demo:** https://kyoungwoon74-eng.github.io/gwanon-greenhouse-copilot/
* **Source:** single `index.html` — no build step, no CDN, no tracking, no network calls.

---

## What the demo does

| Panel | What it shows |
|---|---|
| **Climate read-out** | Dew point (°C, Magnus–Tetens), VPD (kPa, from air temperature and RH) and the condensation margin (°C) for the entered air temperature, relative humidity and leaf-to-air offset. Each value carries a target band and a one-line action. |
| **Condensation alert** | Graded risk (Safe / Watch / High) with a concrete instruction — vent, ramp heating, or raise the pipe temperature before sunrise — instead of a red light. |
| **Control simulator** | Heater, roof vent, fogger and circulation fan buttons that move temperature, humidity and the leaf offset the way the real actuators do, with a running control log. It shows *why* a control was applied, not just that it was. |
| **Work & shipping briefing** | The morning checklist a grower actually needs (irrigation and drain, climate log, condensation check, nutrient solution, harvest and grading, auction message) with a completion bar. |
| **24-hour trend** | Temperature and dew-point traces for the last day with the condensation margin visible as the gap between them — the gap closing overnight is the whole story. |

Cucumber reference bands used in the demo: daytime VPD **0.8–1.2 kPa**,
night **0.4–0.8 kPa**, condensation margin kept **above +1.5 °C**.

## The maths (all in the page, ~40 lines)

```
SVP(T)   = 0.61078 · exp(17.27·T / (T + 237.3))        [kPa]
VP_air   = SVP(T_air) · RH / 100
VPD_air  = SVP(T_air) − VP_air                         [kPa]
T_dew    = 243.04·γ / (17.625 − γ),  γ = ln(RH/100) + 17.625·T / (243.04 + T)
margin   = T_leaf − T_dew                              [°C]
```

A negative margin means the leaf surface is already below the dew point and water
is condensing on it — the condition that drives most winter greenhouse disease
pressure.

## Design principles

* **One file, offline.** Open `index.html` from disk; nothing is fetched.
* **No real farm data.** Every number in the briefing and trend panels is sample
  data and is labelled as such. No addresses, contacts, credentials, controller
  or database contents are included.
* **Advice, not automation.** The demo never claims to actuate a controller. In
  the real system a first release reads telemetry only; setpoint writes stay
  behind a human confirmation.

## Roadmap

1. Read-only telemetry adapter for the greenhouse controller (temperature,
   humidity, pipe temperature, irrigation start/stop).
2. Irrigation and drain ledger (supply vs. drain EC/pH, drainage ratio) with a
   single idempotent write per completed work order.
3. Harvest → grading → shipment → auction-message reconciliation, so settlement
   matches what actually left the farm.
4. "Gwononggwan" (권농관), the on-farm assistant: answers from the farm's own
   records and cites the record it used.

## Run locally

```bash
git clone https://github.com/kyoungwoon74-eng/gwanon-greenhouse-copilot.git
cd gwanon-greenhouse-copilot
open index.html      # or: python3 -m http.server 8080
```

## 한국어 요약

**관온(GWANON) 스마트 온실 코파일럿 — 데모**

충남 보령에서 오이 시설원예 농장(CUCUFARMS)을 운영하며 만든 온실 환경·농작업
관리 프로그램의 공개 데모입니다. 온도·습도·엽온 차이를 입력하면 **이슬점, VPD,
결로 여유(엽온−이슬점)** 를 실시간으로 계산해 결로 위험도와 대응 지침을 보여
줍니다. 난방기·환기·포그·순환팬을 눌러 제어 시뮬레이션을 해 볼 수 있고, 하루
농작업·출하 브리핑 체크리스트와 24시간 온도·이슬점 추이도 함께 있습니다.

- 외부 CDN·빌드 도구 없이 `index.html` 한 파일로 동작합니다(오프라인 가능).
- 실제 농장 데이터·주소·연락처·제어기 접속 정보는 포함하지 않았고, 브리핑 수치는
  모두 예시값입니다.
- 목표는 자동 제어가 아니라 **판단 근거를 주는 것**이며, 실제 시스템의 1차
  버전은 제어기 값을 읽기만 합니다.

## License

MIT — see [LICENSE](LICENSE).
