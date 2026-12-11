# LAS_QC_Petrophysics

A single HTML file that runs in any modern browser. Paste the code into a plain-text editor, save it as las_qc_petrophysics.html, and double-click it. It needs internet only the first time, to fetch React.
On the output path: a web page cannot write to a typed-in path like D:\wells\out.las, because browsers block that for security. Instead, the Save As… button opens your operating system's save dialog, where you choose any folder and filename. This works in Chrome and Edge. Firefox and Safari save to the Downloads folder instead (turn on "ask where to save" in their settings).
Try the "Load synthetic demo" button first. It has deliberately planted spikes, a washout, a flat-line and null gaps, so you can see the QC working before you load real data.

**How the workflow runs**

-	Load & map: drop in a .las file. It reads LAS 1.2/2.0 (wrapped or unwrapped) and auto-detects curves from mnemonics (GR, ILD/LLD/RT, RHOB/RHOZ, NPHI/TNPH, DT/DTC/DTCO, DTS/DTSM, CALI, DRHO, etc.). Fix any wrong picks with the dropdowns. Units are normalised automatically: kg/m³ to g/cc, % to v/v, µs/m to µs/ft, mm to in, conductivity to resistivity. Each conversion is listed on screen.
-	QC: the checks cover physical limits per curve, Hampel spike detection (resistivity tested in log space), flat-lines, null gaps, depth monotonicity and step regularity, washout (CALI vs bit size) and |DRHO|. Washout and DRHO flags null the density. The report table updates live as you change settings and can be downloaded as CSV.
-	Parameters:
    -	Vshale: GR index with linear, Larionov, Clavier or Steiber, and a GR histogram for choosing the clean and shale lines.
    -	Porosity: density, neutron-density average, neutron-density RMS (gas-corrected) or sonic (Wyllie), with optional shale correction.
    -	Archie: a, m, n, Rw, with optional Arps temperature correction.
    -	Vp, Vs, Rho: Vp comes from DT. Vs uses measured DTS where present, otherwise a Greenberg-Castagna or Castagna mudrock estimate. Rho comes from the QC'd RHOB, with optional Gardner fill from Vp where it is missing.

-	Logs: scrollable log tracks with a QC flag track.
-	Export: writes a LAS 2.0 file with DEPT, VSH, PHIT, PHIE, SW, VP, VS and RHO, NULL = −999.25, and every parameter you used recorded in ~PARAMETER. Optionally it adds the QC'd inputs and a QC bitmask curve.
**Please confirm these for your well (defaults are placeholders) **
-	Neutron matrix: NPHI is assumed to be on the same matrix scale as the one you pick. Limestone-scale neutron over sandstone needs the "Neutron shift" field.
-	Rw and temperature: Rw defaults to formation temperature. Tick the temperature correction only if your Rw is quoted at a reference temperature.
-	Archie in shales: Archie is a clean-sand equation. Use the "Sw = 1 where Vsh >" option if you don't want Sw values in shale.
-	Estimated Vs: it assumes brine saturation, so it is not valid in gas or oil zones. The summary shows how many samples are measured and how many estimated.
-	Depth as TVD: the temperature gradient uses logged depth as TVD, so deviated wells need adjusting.

