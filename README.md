# SimBenchCFD (MCP Edition)

Native Windows CFD Workbench & **Model Context Protocol (MCP)** server (`SimBench_MCP.exe`) for **Claude Desktop**, **Claude Code**, **Cursor**, **VS Code**, and **Codex**.

Design parametric 3D CAD (OpenCASCADE), generate 3D meshes with boundary layers (Gmsh), set up & solve OpenFOAM cases (`simpleFoam`, `pimpleFoam`, `rhoSimpleFoam`, `rhoPimpleFoam`, `rhoCentralFoam`, `chtMultiRegionSimpleFoam`, `interFoam`), inspect cutaway meshes, live residuals, monitors, flow fields, and export PDF engineering reports — right from chat or the desktop GUI.

---

## Download
Grab the latest build from **[Releases](https://github.com/harshkgpian/simbench-cfd/releases/latest)**:
- **`SimBenchCFD_Workbench_Installer.exe`** — Windows installer *(recommended)*
- **`SimBenchCFD_Workbench_Portable.zip`** — No-install portable archive

## Prerequisites (External, Free)
Install these separately so SimBench can auto-detect them:
1. **Windows 10 / 11 (64-bit)**
2. **[OpenFOAM for Windows](https://dl.openfoam.com/source/v2512/OpenFOAM-v2512-windows-mingw.exe)** *(ESI-OpenCFD)* — required for solving & `checkMesh`
3. **[Gmsh 5+](https://gmsh.info/#Download)** — required for 3D meshing *(optional if importing existing `.msh` files)*

---

## Connect to Claude Desktop / Cursor / Claude Code (1 Click)
1. Install SimBenchCFD (or unzip `SimBenchCFD_Workbench_Portable.zip` to a permanent folder like `C:\SimBenchCFD\`).
2. Launch **`SimBench_Workbench.exe`**.
3. Click **`Connect MCP`** on the top toolbar:
   - **Claude Desktop** → click **Auto-Configure Claude Desktop** *(handles both standard and Windows MSIX installs)*, then **quit Claude Desktop from the system tray** and reopen it.
   - **Cursor** → click **Auto-Configure Cursor** and reload Cursor.
   - **Claude Code / Codex** → click **Copy** next to the CLI command and run it in your terminal.

Manual MCP JSON snippet:
```json
{
  "mcpServers": {
    "simbench-cfd": {
      "command": "C:\\path\\to\\SimBench_MCP.exe",
      "args": []
    }
  }
}
```

## Try These Prompts in Claude Desktop
- *"Create a new SimBench project called `cylinder.sb`, build a 2D-thin channel with a 20 mm cylinder obstacle, tag inlet/outlet/walls, show me the 3D CAD, and generate a mesh."*
- *"Show me the mesh with a Y cutaway section at 50%."*
- *"Set air at 10 m/s with kOmegaSST, run `simpleFoam`, and show me the live residuals."*
- *"Plot velocity magnitude and pressure contours, check monitor drift, and generate a PDF report."*

---

## Features
- **CAD View** — OpenCASCADE parametric scripting + face table + named selections + Ghost mode
- **Mesh View** — Interactive X/Y/Z cutaway section slider, Cut Line, prism boundary layers, quality check
- **Residuals** — Separate Momentum / Pressure / Turbulence / Energy plots, Courant #, bounding warnings, solver log tail
- **Monitors** — Individual or normalized multi-monitor curves, drift % stability indicator, CSV export
- **SimBench Post** — Planes, Polylines, Iso-surfaces, Vectors, Streamlines, Volume Clips, Force/Torque calculator
- **Background Solving** — Long OpenFOAM runs detach cleanly (no 4-minute MCP timeouts) and stream live to the **Residuals** tab
- **Report View** — Native engineering PDF reports with embedded CAD, mesh cutaway, convergence, monitor, and field visuals

---

## Pro Support & Custom CFD
SimBenchCFD is free to download and use with no artificial cell caps.  
For **enterprise deployments**, **high-cell-count / HPC workflows**, **custom OpenFOAM solvers & automation**, or **dedicated CFD engineering support**, open an issue or reach out at: **your-email@example.com**.

## Third-Party Software Notices
SimBenchCFD dynamically links against **Qt 6** (LGPLv3), **VTK** (BSD 3-Clause), and **OpenCASCADE** (LGPL 2.1), and integrates externally with user-installed **OpenFOAM** (GPLv3) and **Gmsh** (GPLv2+). OpenFOAM and Gmsh are not owned by SimBenchCFD.
