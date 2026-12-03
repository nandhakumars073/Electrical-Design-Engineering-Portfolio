# ⚡ Electrical Design Engineering Portfolio
**Nandha Kumar S** | B.E. Electrical & Electronics Engineering (2026) | Bengaluru, India  
**Focus:** LV/MV Power Distribution (`11 kV / 433 V`) • Switchgear & Busbar Design (`IEC 61439`) • Protection & Selectivity • VFD & Motor Control (`IEC 60947 / 61800`) • Earthing (`IS 3043`)

---

## 📂 Projects Overview

| # | Project | Key Ratings | Standards | Workbook | Drawings (PNG) | ZWCAD (.dwg) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **01** | 500 kVA LT Power Distribution & Panel Design | `11 kV / 433 V`, `500 kVA` (`Dyn11`), `13.33 kA` | `IEC 60364`, `IEC 60947`, `IS 3043`, `IS 732` | [Workbook](01-500kVA-LT-Power-Distribution/01-500kVA-LT-Power-Distribution/Workbook/Project1_LT_Power_Distribution_Design.xlsx) | [Drawings](./01-500kVA-LT-Power-Distribution/Drawings) | [ZwCad](./01-500kVA-LT-Power-Distribution/01-500kVA-LT-Power-Distribution/ZwCad) |
| **02** | 11 kV / 433 V Substation & 55 kW VFD Control | `11 kV / 433 V`, `800 kVA` + `500 kVA DG`, `17.78 kA` | `IEC 60364`, `IEC 61800`, `IEC 60947` | [Workbook](./02-11kV-433V-Substation-VFD-Design/02-11kV-433V-Substation-VFD-Design/Project2_HV_LV_Industrial_Design.xlsx) | [Drawings](./02-11kV-433V-Substation-VFD-Design/02-11kV-433V-Substation-VFD-Design/Drawings) | [ZwCad](./02-11kV-433V-Substation-VFD-Design/02-11kV-433V-Substation-VFD-Design/ZwCad) |
| **03** | IEC 61439 Busbar Withstand & Selectivity Study | `415 V`, `2000 A`, `50 kA (1s)` / `110 kA Ipk`, `Form 4b` | `IEC 61439-1/-2`, `IEC 60865-1` | [Workbook](./03-IEC61439-Switchgear-Selectivity/03-IEC61439-Switchgear-Selectivity/Project2_HV_LV_Industrial_Design.xlsx) | [Drawings](./03-IEC61439-Switchgear-Selectivity/03-IEC61439-Switchgear-Selectivity/Drawings) | [ZwCad](./03-IEC61439-Switchgear-Selectivity/03-IEC61439-Switchgear-Selectivity/ZwCad) |

---

## 01. 500 kVA (11 kV / 433 V) LT Power Distribution, Motor Control & Earthing
* **Deliverables:** [Workbook](./01-500kVA-LT-Power-Distribution/01-500kVA-LT-Power-Distribution/Project1_LT_Power_Distribution_Design.xlsx) | [Drawings (PNG)](./01-500kVA-LT-Power-Distribution/Drawings) | [ZWCAD Source (.dwg)](./01-500kVA-LT-Power-Distribution/01-500kVA-LT-Power-Distribution/ZwCad)
* **ZWCAD Files:** [`DWG-01-SLD.dwg`](./01-500kVA-LT-Power-Distribution/01-500kVA-LT-Power-Distribution/ZwCad/DWG-01-SLD.dwg) | [`DWG-02-CTRL.dwg`](./01-500kVA-LT-Power-Distribution/01-500kVA-LT-Power-Distribution/ZwCad/DWG-02-CTRL.dwg) | [`DWG-03-GA-EAR.dwg`](./01-500kVA-LT-Power-Distribution/01-500kVA-LT-Power-Distribution/ZwCad/DWG-03-GA-EAR.dwg)
* **Scope:** Load schedule (`381.0 kW` connected / `307.65 kW` max demand), **500 kVA `Dyn11`** transformer (`%Z = 5.0%`, `13.33 kA` LV fault), **175 kVAR** detuned APFC bank (`0.806` to `0.98` PF), `0.85` derated XLPE cables (`< 1.1%` voltage drop), **800A 4P EDO ACB (`36 kA`)**, Star-Delta (`45 kW`) and DOL (`11 kW`) interlocking schematics, and an 8-pit **`IS 3043` earthing grid** (`< 1.0 Ω`).

---

## 02. 11 kV / 433 V Industrial Substation, Protection Coordination & 55 kW VFD Control
* **Deliverables:** [Workbook](./02-11kV-433V-Substation-VFD-Design/02-11kV-433V-Substation-VFD-Design/Project2_HV_LV_Industrial_Design.xlsx) | [Drawings (PNG)](./02-11kV-433V-Substation-VFD-Design/02-11kV-433V-Substation-VFD-Design/Drawings) | [ZWCAD Source (.dwg)](./02-11kV-433V-Substation-VFD-Design/02-11kV-433V-Substation-VFD-Design/ZwCad)
* **ZWCAD Files:** [`DWG-04-HVLV-SLD.dwg`](./02-11kV-433V-Substation-VFD-Design/02-11kV-433V-Substation-VFD-Design/ZwCad/DWG-04-HVLV-SLD.dwg) | [`DWG-05-VFD-CTRL.dwg`](./02-11kV-433V-Substation-VFD-Design/02-11kV-433V-Substation-VFD-Design/ZwCad/DWG-05-VFD-CTRL.dwg)
* **Scope:** Sized an **800 kVA, 11 kV / 433 V, `Dyn11`** transformer (`%Z = 6.0%`, `1066.6 A` FLC, `17.78 kA` prospective LV fault) paired with a **500 kVA standby DG set** via interlocked bus-coupler protection, `1250A` LSI ACB incomer, upstream `11 kV` VCB (`50/51` and `50N/51N`) grading, and **55 kW VFD** power/control schematics (`3–5%` input choke, EMC filter, shielded VFD cable, `4–20 mA` speed ref, `RO1/RO2` status).

![Substation SLD](./02-11kV-433V-Substation-VFD-Design/02-11kV-433V-Substation-VFD-Design/Drawings/DWG-04-HVLV-SLD.png)

---

## 03. IEC 61439 Busbar Withstand, Form 4b Compartmentation & Breaker Selectivity
* **Deliverables:** [Workbook](./03-IEC61439-Switchgear-Selectivity/03-IEC61439-Switchgear-Selectivity/Project2_HV_LV_Industrial_Design.xlsx) | [Drawings (PNG)](./03-IEC61439-Switchgear-Selectivity/03-IEC61439-Switchgear-Selectivity/Drawings) | [ZWCAD Source (.dwg)](./03-IEC61439-Switchgear-Selectivity/03-IEC61439-Switchgear-Selectivity/ZwCad)
* **Scope:** Designed a **2000 A, 415 V, 50 kA (`1.0 s`) / 110 kA (`Ipk`)** main switchboard busbar using **2 x (`80 x 10 mm`) electrolytic copper strips per phase** (`1600 mm²` vs. `349.7 mm²` minimum adiabatic thermal requirement), **Form 4b** internal separation, and a 4-tier time-current selectivity hierarchy (`2000A ACB` to `630A MCCB` to `160A VFD MCCB + OLR` to `6A Control MCB`).

![Project 3 Drawing Preview](./03-IEC61439-Switchgear-Selectivity/03-IEC61439-Switchgear-Selectivity/Drawings/DWG-04-HVLV-SLD.png)
