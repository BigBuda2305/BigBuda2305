# Alexis Garcia (`BigBuda2305`)

**Mechatronics & Automation Engineer** · Mexico City  
[LinkedIn](https://www.linkedin.com/in/aagr230502)

I design and validate end-to-end engineering systems spanning **24V industrial hardware**, **3D CAD**, **IEC 61131-3 PLC control**, **digital twins**, and **Python engineering tooling**.

---

## Core Engineering Areas

- **Industrial Automation & Digital Twins:** Ladder Diagram (LD) and Structured Text (ST) on OpenPLC v4, real-time Modbus TCP integration, and 3D simulation cells in Open Industry Project (OIP).
- **Process Control & Modeling:** Continuous/discrete PID modeling in Scilab, *anti-windup* clamping, and *bumpless* Auto/Manual transfer validated against PLC logic.
- **ECAD / MCAD Hardware:** 24V DC opto-isolated I/O schematics and PCB layout in KiCad (ERC/DRC verified, Gerber/BOM packages) paired with 3D DIN-rail enclosures in FreeCAD.
- **Software, Data & Diagnostics:** Deterministic Python ETL pipelines (`pandas`, `openpyxl`, `pytest`) and ISO 14229 UDS vehicle diagnostics with transactional safety (`CLI`/`TUI`/`MCP`).

---

## Selected Systems

| # | System | Stack | Verified Outcome |
| :--- | :--- | :--- | :--- |
| **01** | **Production Report & Data Validator** | Python, `pandas`, `openpyxl`, `pytest` | `20/20` tests passed; row-level audit across CSV/XLSX inputs |
| **02** | **PLC Sorting Conveyor Station** | OpenPLC v4 (LD), Modbus TCP, OIP | `26` Ladder rungs, `100 ms` polling, synchronized diverter & jam fault |
| **03** | **1000 L Tank PID Process Control** | Scilab, OpenPLC (ST), `unittest` | `2.40%` overshoot (`< 2.5%`), *bumpless* transfer (`5/5` PASS) |
| **04** | **24V Industrial I/O Module & DIN Enclosure** | KiCad `10.0.8`, FreeCAD `26.3.0` | `100×75 mm` PCB, `0` ERC/DRC errors, `9` Gerbers, EN 50022 DIN case |
| **05** | **Parametric Fill Tank Digital Twin** | FreeCAD, OIP, Structured Text | Live parametric tank + `355 ml` part, `1/1` automated cycle test |
| **07** | **3×3 m Modular Exhibition Stand** | FreeCAD (`freecad-mcp`, CSG) | Parametric `[0, 3000] mm` assembly verified across 5 standard views |
| **08** | **BMW 120i F20 UDS Scanner & Coder** | Python, ISO 14229 UDS, TUI, MCP | `6`-ECU scan, voltage/backup/rollback transactions (`38/38` PASS) |

---

## Toolchain

**Control & Simulation:** `OpenPLC Editor / Runtime v4` · `Scilab / Xcos` · `Open Industry Project` · `Modbus TCP`  
**CAD & Hardware:** `KiCad` · `FreeCAD` · `Gerber / STEP / BOM`  
**Software & Testing:** `Python` · `pandas` · `openpyxl` · `pytest` · `Git` · `Docker`
