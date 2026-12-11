<p align="center">
  <img src="./assets/banner.svg" alt="Alexis García — Mecatrónica, Automatización y Maker Lab" width="100%" />
</p>

Soy ingeniero en mecatrónica y *maker* en Ciudad de México. Me mueve cerrar el ciclo completo entre el mundo físico y el software: diseñar una tarjeta de 24 V en KiCad, modelar su gabinete en FreeCAD, programar la lógica en PLC y validar cada señal con simulación o pruebas automatizadas en Python.

Cuando no estoy peleando con un lazo PID o enrutando pistas, trabajo con hip-hop y rap de fondo, sigo de cerca el anime y exploro herramientas nuevas —desde gemelos digitales hasta servidores MCP— para ver hasta dónde pueden acelerar el flujo real de ingeniería.

---

### Del taller a la pantalla

<table>
  <tr>
    <td width="50%" align="center">
      <img src="./assets/freecad_enclosure.png" alt="Gabinete riel DIN con PCB 24V en FreeCAD" width="100%" /><br/>
      <sub><strong>ECAD + MCAD:</strong> PCB 24V (0 errores DRC) dentro de su gabinete DIN EN 50022.</sub>
    </td>
    <td width="50%" align="center">
      <img src="./assets/oip_fill_cell.png" alt="Celda de llenado paramétrica en Open Industry Project" width="100%" /><br/>
      <sub><strong>Gemelo Digital:</strong> Tanque paramétrico FreeCAD operando en celda OIP con ST.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="./assets/scilab_pid.png" alt="Respuesta PID en Scilab" width="100%" /><br/>
      <sub><strong>Control PID:</strong> Rampa, perturbación y apertura de válvula en cisterna de 1000 L.</sub>
    </td>
    <td width="50%" align="center">
      <img src="./assets/bmw_tui.png" alt="TUI de diagnóstico UDS para BMW F20" width="100%" /><br/>
      <sub><strong>Diagnóstico UDS:</strong> TUI en Python para escaneo de ECUs y telemetría BMW F20.</sub>
    </td>
  </tr>
</table>

---

### Sistemas construidos

| # | Proyecto | Stack principal | Resultado verificado |
| :--- | :--- | :--- | :--- |
| **01** | **Validador y Automatizador de Reportes** | Python, `pandas`, `openpyxl`, `pytest` | `20/20` pruebas aprobadas; auditoría por fila en CSV/XLSX |
| **02** | **Estación Clasificadora PLC** | OpenPLC v4 (Ladder), Modbus TCP, OIP | `26` escalones, polling `100 ms`, desvío y falla de atasco |
| **03** | **Control PID de Cisterna 1000 L** | Scilab, OpenPLC (`ST`), `unittest` | `2.40%` sobreimpulso, transferencia *bumpless* (`5/5` PASS) |
| **04** | **Interfaz I/O Industrial 24V + DIN** | KiCad `10.0.8`, FreeCAD `26.3.0` | PCB `100×75 mm`, `0` errores ERC/DRC, `9` Gerbers + STEP |
| **05** | **Gemelo Digital de Llenado** | FreeCAD, OIP, Structured Text | Lata `355 ml` + tanque paramétrico (`1/1` test automático) |
| **07** | **Stand Modular 3×3 m** | FreeCAD (`freecad-mcp`, CSG) | Geometría paramétrica dentro de `[0, 3000] mm` en 5 vistas |
| **08** | **Escáner y Codificador OBD-II UDS** | Python, ISO 14229 UDS, TUI, MCP | `6` ECUs simuladas, transacciones con *rollback* (`38/38` PASS) |

---

### Herramientas de cabecera

`OpenPLC` · `Scilab` · `Open Industry Project` · `KiCad` · `FreeCAD` · `Python` · `Docker` · `Modbus TCP`

[Conectar en LinkedIn](https://www.linkedin.com/in/aagr230502)
