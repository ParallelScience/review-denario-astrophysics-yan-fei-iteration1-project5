# **_Skepthical_** review: *The Instantaneous Convective-Radiative Fingerprint on Mass Ejection in a Red Supergiant Binary: A 3D Morphological and Statistical Analysis*

## Summary

The manuscript develops a structured post-processing pipeline to analyze an instantaneous 3D radiation-hydrodynamics snapshot of a red supergiant (RSG) binary interaction (Sec. 2). The authors define three regions of interest (photosphere via an optical-depth shell; a “nascent stream” via density/geometry/velocity criteria; and a neighborhood around L1; Secs. 2.2.1–2.2.3), identify photospheric convective updraft plumes and stream clumps via connected-component labeling (Secs. 2.3.1, 2.3.3), trace streamlines from strong updrafts (Sec. 2.3.2), and reconstruct gas, radiation, and gravitational force fields from $\nabla p_{\rm gas}$, $\nabla\cdot \mathbf{P}_{\rm rad}$, and a Roche potential (Sec. 2.4). Using these reconstructed fields, the paper defines “supersonic launch sites” on the photosphere where the net radial force is outward and $v_r$ exceeds the local sound speed (Sec. 2.5.1), reporting 94 such sites and concluding that all are radiation-force dominated with an “effectively infinite” ratio $R = |\mathbf{F}_{\rm rad, r}|/|\mathbf{F}_{\rm gas, r}|$ (Sec. 3.2). The paper also compares an instantaneous summed photospheric launch rate ($\dot{M}_{\rm launch} \approx 9.79$ in simulation units) to an “L1-crossing” rate computed on a spherical surface at $r = r_{\rm L1}$ ($\dot{M}_{\rm L1} \approx 1.15$), inferring an $\approx 8.5\times$ discrepancy and discussing instantaneous inefficiency via fallback/winds/time-lag/circumbinary accumulation (Secs. 3.3–3.4, 4). The pipeline and qualitative morphology (vigorous, multi-scale convection; strongly clumpy stream) are promising, but several headline quantitative conclusions depend sensitively on (i) single-snapshot representativeness, (ii) ambiguous L1-flux geometry/definitions, and (iii) an under-specified/partially failing force-reconstruction method (especially $\nabla\cdot\mathbf{P}_{\rm rad}$ and the L1 region), with limited validation and uncertainty characterization (Secs. 2.1, 2.2–2.5, 3.2–3.3).

## Strengths

- The paper targets an important and timely problem: how multi-D convection and radiation interact with binary mass transfer from extended donors, where 1D prescriptions are known to be inadequate (Sec. 1).
- The analysis workflow is clearly modularized (masks $\rightarrow$ segmentation $\rightarrow$ streamline tracing $\rightarrow$ force reconstruction $\rightarrow$ launch-site cataloging; Secs. 2.2–2.5), which is valuable for reuse on other snapshots/models.
- The qualitative 3D picture of the photosphere and nascent stream—multi-scale convection and strong clumpiness—is compelling and well supported by the visualizations (notably Figs. 1–4, 6; Sec. 3.1).
- Defining launch sites using both kinematics ($v_r > c_s$) and dynamics (net outward radial force) is a physically motivated step beyond purely geometric stream definitions (Sec. 2.5.1).
- The attempt to connect local surface ejection ($\dot{M}_{\rm launch}$) with a larger-scale transfer diagnostic ($\dot{M}_{\rm L1}$) is a useful framing that could motivate future time-dependent/trajectory-based analyses (Sec. 3.3).

## Major issues

1.  **Single-snapshot analysis is used to support strong, general physical statements (e.g., “100%” radiation-dominated launch sites; $\approx 8.5\times$ launch-to-L1 discrepancy; broad inferences about inefficiency, winds, fallback), but no temporal context or variability is provided (Secs. 1, 2.1, 3.2–3.4, 4). A single snapshot also makes the $\dot{M}_{\rm launch}$ vs $\dot{M}_{\rm L1}$ comparison vulnerable to time-lag/advection effects (material launched at the photosphere may reach the L1 neighborhood at $t+\Delta t$, not $t$).**
    
    *Recommendation:* Either (a) extend the analysis to multiple snapshots spanning at least several convective turnover times and a meaningful fraction of an orbit, repeating the headline diagnostics (counts of launch sites; distributions of $R$; $\dot{M}_{\rm launch}$; a properly defined $\dot{M}_{\rm L1}$; clump statistics), or (b) consistently restrict claims to “this snapshot” and add a dedicated limitations paragraph/subsection in Sec. 4. In either case, add snapshot context in Sec. 2.1 (simulation time/orbital phase; whether mass transfer is rising/steady/declining) and estimate an advection time from the photosphere to the L1 region using typical distances/velocities to discuss whether comparing $\dot{M}_{\rm launch}(t)$ to $\dot{M}_{\rm L1}(t)$ is meaningful without a time offset.

2.  **The “Integrated L1-crossing rate” $\dot{M}_{\rm L1}$ is defined as an outward radial flux integral over a full spherical surface at $r = r_{\rm L1}$ (Secs. 2.2.3, 3.3), which is not geometrically equivalent to mass flow through the L1 nozzle in a binary potential. A donor-centered sphere at $r_{\rm L1}$ mixes unrelated solid angles (wind-like outflow, non-transfer circulation) and can also miss transfer that is not purely radial with respect to the donor ($\vec{v}\cdot\vec{n}$ mismatch). This directly affects the central $\approx 8.5\times$ discrepancy and the downstream physical interpretation (Secs. 3.3–3.4, 4).**
    
    *Recommendation:* Redefine and/or supplement $\dot{M}_{\rm L1}$ with a geometrically appropriate L1 diagnostic: e.g., flux through (i) a plane normal to the line of centers at the L1 $x$-position, using $\vec{v}\cdot\vec{n}$, or (ii) a small sphere/patch centered on the L1 point, or (iii) a patch on the $r=r_{\rm L1}$ sphere restricted to the L1-facing solid angle. Report sensitivity to patch size and to the chosen surface location ($\pm 5$–$10\%$ in position). If the paper keeps the donor-centered spherical integral, rename it to avoid implying it is strictly an L1-nozzle crossing rate, and present both measures side-by-side in Sec. 3.3.

3.  **The force reconstruction—especially the radiation force $\mathbf{F}_{\rm rad} = -\nabla\cdot \mathbf{P}_{\rm rad}$ in spherical coordinates—is under-specified and only partially successful (Secs. 2.4.1–2.4.2). The manuscript explicitly reports “no finite force data” in the L1 ROI (Secs. 2.4.2, 3.2), yet force-based conclusions (and L1-centric narrative phrasing) remain prominent (Secs. 3.2–3.4, 4). In addition, the key claim that all 94 launch sites have “effectively infinite” $R = |\mathbf{F}_{{\rm rad},r}|/|\mathbf{F}_{{\rm gas},r}|$ indicates division by (near-)zero and is not, by itself, a robust demonstration of radiation dominance (Sec. 3.2).**
    
    *Recommendation:* Strengthen Secs. 2.4 and 3.2 with auditable definitions and validation: (1) provide explicit component formulas for $(\nabla\cdot\mathbf{P}_{\rm rad})_r, (\nabla\cdot\mathbf{P}_{\rm rad})_{\theta}, (\nabla\cdot\mathbf{P}_{\rm rad})_{\phi}$ in spherical coordinates (appendix is fine), including all geometric terms; (2) state clearly whether $\mathbf{P}_{\rm rad}$ is stored in a coordinate basis or orthonormal basis, and how that maps to the divergence implementation; (3) document differencing order, stencil/boundary handling, and any smoothing/filters; (4) add a verification test (analytic tensor field in spherical coordinates, or cross-check against a native code output of radiation force if available) to demonstrate numerical correctness at representative gradients; (5) explicitly diagnose what “no finite force data” means (NaNs/infs/masks; which term(s); what fraction of cells) and either repair the method for ROI 3 (e.g., one-sided stencils, excluding a thin boundary layer, smoothing then differencing, slightly expanding ROI) or strictly remove/soften any interpretation that depends on local forces near L1.

4.  **The “radiation-dominated launch” conclusion currently hinges on an ill-posed ratio $R = |\mathbf{F}_{{\rm rad},r}|/|\mathbf{F}_{{\rm gas},r}|$ when $\mathbf{F}_{{\rm gas},r} \approx 0$ (Sec. 3.2), conflating true physical dominance with numerical cancellation/under-resolution. The reported universality (100% of sites) is surprising in a compressible convective photosphere (Secs. 2.3, 3.1–3.2) and requires more robust statistics than “effectively infinite.”**
    
    *Recommendation:* Replace the singular diagnostic with robust alternatives and report distributions: (1) use accelerations ($\mathbf{F}/\rho$) consistently; (2) define finite dominance thresholds (e.g., radiation-dominated if $R>10$, gas-dominated if $R<0.1$, intermediate otherwise) and show a histogram/CDF of $\log_{10} R$; (3) introduce an explicit floor $\epsilon$ for $|\mathbf{F}_{{\rm gas},r}|$ tied to numerical precision/resolution and report how many cells/sites fall below it; (4) report medians and percentiles of $|\mathbf{F}_{{\rm gas},r}|$ and $|\mathbf{F}_{{\rm rad},r}|$ at (i) all photospheric cells and (ii) launch sites, including sign information. If radiation dominance persists under these changes, explain why it is expected for this particular model using simulation parameters (Sec. 2.1) and/or an Eddington-like argument.

5.  **Essential information about the underlying simulation and physical closures is missing or ambiguous (Sec. 2.1), preventing evaluation of whether the force balance and launch behavior are physical or artifacts. In particular: radiative transfer method/closure (e.g., FLD/M1/VET), opacity treatment (and its relationship to the constant $\kappa$ used for $\tau$ in Sec. 2.2.1), equation of state, resolution/grid details, boundary conditions, and the binary/stellar parameters that set $r_{\rm L1}$ and the Roche potential are not fully documented (Secs. 2.1, 2.2.1, 2.4.1). The Roche potential expression is also ambiguous regarding the rotating-frame origin (donor vs barycenter) and centrifugal term (Sec. 2.4).**
    
    *Recommendation:* Expand Sec. 2.1 (or add a dedicated “Simulation setup” subsection) to include: code name/version; radiation transport scheme and what is output as $\mathbf{P}_{\rm rad}$ (basis/closure); opacity model/tables and whether $\kappa$ is spatially variable; EOS ($\gamma$, radiation coupling if any); grid geometry/extents/resolution and boundary conditions; donor/companion masses, separation, orbital period/$\omega$, donor radius/luminosity/evolutionary state. In Sec. 2.4, define the rotating frame unambiguously (origin, axis, meaning of $r$ and $r_{\rm companion}$) and write $\Phi$ consistently in that frame; in Sec. 2.2.3, state how $r_{\rm L1}$ is computed (e.g., solve $d\Phi/dx=0$ along the line of centers) and provide the parameters used.

6.  **ROI definitions and thresholds may bias the morphology and the headline rates, but robustness is not quantified (Secs. 2.2.1–2.2.3, 2.3.3, 3.1, 3.3). Examples: photosphere defined by $0.5 < \tau < 2$ with constant $\kappa$ (Sec. 2.2.1); nascent stream requires $r>r_{\rm L1}$ plus an overdensity threshold relative to shell median and a velocity-direction condition (Sec. 2.2.2); clumps defined above an 80th percentile (Sec. 2.3.3). These choices can strongly impact plume/launch-site identification, clump counts, and the inferred $\dot{M}_{\rm launch}/\dot{M}_{\rm L1}$ ratio.**
    
    *Recommendation:* Add a sensitivity/robustness section (brief, or appendix) that varies: $\tau$ bounds (e.g., $0.3$–$3$), $\kappa$ (or use local $\kappa$ if available), stream overdensity factor (e.g., $3$–$10\times$), clump percentile (e.g., $70$–$90\%$), and (if kept) the $r>r_{\rm L1}$ condition. Report how counts (plumes/clumps/launch sites), typical sizes/masses, $\dot{M}_{\rm launch}$, and the chosen L1/transfer flux diagnostic(s) change; present key outcomes as ranges/error bars rather than single numbers in Sec. 3.3.

7.  **The physical interpretation of “launch sites” and the $\dot{M}_{\rm launch}$ vs $\dot{M}_{\rm L1}$ discrepancy is currently more categorical than the presented diagnostics support (Secs. 2.5.1, 3.2–3.4, 4). Supersonic $v_r$ at $\tau\sim 1$ may reflect shocks or transient wave fronts rather than sustained ejection, and from a single snapshot the manuscript cannot distinguish bound fallback from unbound wind or delayed transfer. The discussion invokes fallback/winds/circumbinary accumulation without quantitative binding/trajectory checks (Secs. 3.3.2, 3.4, 4).**
    
    *Recommendation:* Temper the language in Secs. 3.3–3.4 and 4 or add simple quantitative discriminants: (1) define how $c_s$ is computed (gas-only vs radiation-modified; Sec. 2.5.1) and show a distribution of $v_r/c_s$ for launch sites (Sec. 3.2); (2) compute a bound/unbound proxy (specific energy or Bernoulli-like parameter in the rotating frame) for material at launch sites and in the nascent stream to estimate what fraction is plausibly unbound; (3) use existing streamline tracing (Sec. 2.3.2) to categorize streamlines from launch sites by whether they enter ROI 2, cross the chosen L1 surface, or return toward the donor, and report approximate fractions. Even coarse statistics would substantially strengthen the interpretation of instantaneous “inefficiency.”

8.  **Key quantitative claims rely heavily on external CSV catalogs rather than in-paper summaries (Secs. 3.1–3.3), and at least one reported quantity appears internally inconsistent: plume “projected surface areas” up to $>3\times 10^7\, R_\odot^2$ exceed the surface area of a sphere with radius $\sim 1000\, R_\odot$ ($\sim 1.3\times 10^7\, R_\odot^2$), suggesting a definition/unit/thickness issue (Sec. 3.1; also raised by the plume-area discussion).**
    
    *Recommendation:* Make the manuscript self-contained by adding compact tables/figure panels summarizing each catalog (plumes, clumps, launch sites): medians, IQR, extrema for areas/volumes/masses/fluxes/velocities, and concentration metrics (e.g., top-$N$ contribution to $\dot{M}_{\rm launch}$). Explicitly define how “area” is computed on the photospheric shell (cell-face area vs thick-shell area; include the exact $dA$ expression; see also Sec. 2.5 mass-flux sums) and reconcile the maximum areas with the actual photospheric radius distribution (e.g., report min/median/max $r$ for $0.5<\tau<2$ in Sec. 3.1). If areas are integrated over a finite shell thickness, rename accordingly (e.g., “shell area” vs “surface area”).

9.  **Many headline values are reported only in simulation/code units without a clear mapping to physical units or uncertainties (Secs. 2.1, 3.1–3.3). This limits astrophysical interpretability and comparison to other RSG mass-loss/mass-transfer studies.**
    
    *Recommendation:* In Sec. 2.1, provide the unit conversion (length/mass/time) and then report key results in both code and physical units (e.g., $M_\odot~{\rm yr}^{-1}$, ${\rm km}\,{\rm s}^{-1}$, $R_\odot$). Where sensitivity tests are performed (ROIs, thresholds, L1-surface definition), propagate these into ranges/error bars for $\dot{M}_{\rm launch}$, $\dot{M}_{\rm L1}$ (or its improved replacement), and their ratio in Sec. 3.3.

## Minor issues

1.  The provenance/choice of the analyzed snapshot is not well justified, and “representative” language appears without evidence (Secs. 1, 2.1, 3.4).
    
    *Recommendation:* In Sec. 2.1, state why this snapshot was chosen (representative vs extreme), where it sits in the simulation timeline (e.g., number of orbits since onset of interaction), and provide one or two global time-series context diagnostics if available (e.g., total mass-loss rate, luminosity, or a simple transfer proxy over nearby outputs). Adjust wording in Secs. 1 and 3.4 accordingly.

2.  The optical-depth definition uses an upper limit of $\infty$ in the integral although the domain is finite, and the text says “integrated radially inward from the outer boundary,” which implies an upper limit at $r_{\rm out}$ (Sec. 2.2.1).
    
    *Recommendation:* Replace $\infty$ with $r_{\rm out}$ explicitly (or state that $\infty$ denotes $r_{\rm out}$ in practice) and clarify the ray/path used (radial integration along coordinate lines) and how non-monotonic density along rays is handled.

3.  Streamline tracing (Sec. 2.3.2) is missing numerical details needed to assess robustness and reproducibility (integrator order, step control, interpolation, termination criteria).
    
    *Recommendation:* Expand Sec. 2.3.2 to state the integration method (e.g., RK4), step size/arc-length or time-step strategy, interpolation scheme for $v$, and precise termination/entry criteria for ROI 2 (and/or the chosen L1 surface).

4.  The definition of sound speed $c_s$ used in the supersonic criterion is not specified; in radiation-influenced flows the choice (gas-only vs effective) affects classification (Secs. 2.5.1, 3.2).
    
    *Recommendation:* Define $c_s$ explicitly in Sec. 2.5.1 (formula and variables used) and add a brief distribution plot or summary stats of $v_r/c_s$ for photospheric cells and launch sites in Sec. 3.2.

5.  Figures (notably Figs. 1–4, 6) often lack explicit units/log-base labeling on colorbars/axes and key contextual metadata (time/orbital phase; coordinate frame; slice thickness; positions of donor/companion/L1; direction to companion).
    
    *Recommendation:* Revise captions and labels to include units and log base (e.g., $\log_{10} \rho$ [g cm$^{-3}$]), specify coordinate frame and slice geometry, and add markers for donor/companion/L1 and the line of centers. Clarify whether plotted quantities are in code or physical units.

6.  Figure accessibility/readability: some overlays/contours reduce interpretability; color choices may not be colorblind-safe; fonts/lines may be small for print (Figs. 1–4, 6).
    
    *Recommendation:* Adopt colorblind-safe palettes, increase font/line sizes, differentiate contours with line styles, and consider alternate panels without overlays or with transparency where overlays obscure the underlying field.

7.  The Introduction would benefit from a more structured positioning relative to prior multi-D work on RSG convection and binary mass transfer (Sec. 1).
    
    *Recommendation:* Add a short “Related work / context” paragraph in Sec. 1 summarizing the closest 3D RHD/RLOF studies and clearly stating what is new here (snapshot-based force reconstruction; launch-site cataloging; clump/plume segmentation; cross-scale flux comparison).

8.  Data/code availability and reproducibility are not clearly addressed despite reliance on derived catalogs and substantial post-processing (Secs. 2–3).
    
    *Recommendation:* Add a Data/Code Availability statement indicating whether the snapshot (or derived masks/catalogs) and analysis scripts will be archived (e.g., DOI repository) and under what conditions they can be accessed.

9.  Some manuscript elements read as internal or nonstandard for journal submission (e.g., workflow-phase labels like “Phase 5” in figure captions; CSV file names in the main text; unusual affiliation line noted in the unstructured report).
    
    *Recommendation:* If targeting a journal, remove or rephrase internal workflow labels unless they are defined in the main text, cite catalogs as “Supplementary Table/Data” rather than raw filenames, and ensure affiliations/keywords match standard scientific style.

## Very minor issues

1.  Formatting and typographic inconsistencies: mixed heading styles, HTML entities in math (e.g., “&gt;$”), inconsistent capitalization/hyphenation of key terms, and truncated text (e.g., Sec. 3.4 bullet ending “approximately 88.5 ...”).
    
    *Recommendation:* Proofread to standardize section formatting and terminology, replace HTML entities with proper symbols, and fix truncated/incomplete sentences (especially in Sec. 3.4).

2.  Notation conflict: $\theta$ is used both as a spherical coordinate and as an angle between vectors (cos($\theta$) = ($\mathbf{F}_{\rm rad}\cdot\vec{v}$)/($|\mathbf{F}_{\rm rad}||\vec{v}|$)).
    
    *Recommendation:* Use a distinct symbol for the inter-vector angle (e.g., $\alpha$) to avoid confusion.

3.  Some quantities are introduced without immediate definition (e.g., $dA$ expression; $c_s$ symbol introduction; exact meaning of “simulation units” in figure labels/captions).
    
    *Recommendation:* Add brief in-text definitions at first use (or a notation table), including the explicit spherical-grid area element used in mass-flux sums (e.g., $dA = r^2 \sin \theta\, \Delta \theta\, \Delta \phi$, or the exact face-area formula implemented).


## Key statements and references

- • **Mass transfer between components in binary star systems profoundly influences stellar evolution and underpins a wide range of energetic transient phenomena, including Type Ia supernovae and X-ray binaries, making accurate modeling of these processes essential for understanding their progenitors [11].**
  - _Reference(s):_ [11]

- • **Traditional one-dimensional or two-dimensional models, and even some three-dimensional simulations that rely on time-averaged quantities or simplified stellar interior treatments, are unable to capture the instantaneous, localized interplay between turbulent convection, strong radiation fields, and the origin of the nascent mass transfer stream in Red Supergiant binaries, leading to significant uncertainties in predicted mass transfer efficiencies and evolutionary pathways [11].**
  - _Reference(s):_ [11]

- • **Theoretical expectations for evolved Red Supergiant stars predict vigorous, multi-scale convection that produces highly non-uniform photospheric surfaces, a behavior that is consistent with the complex mosaic of large-scale upwelling plumes and down-drafting lanes seen in the simulated RSG photosphere [11].**
  - _Reference(s):_ [11]

- • **The numerical challenges and extreme gradients encountered when resolving the vicinity of the L1 Lagrange point in binary systems, as highlighted by the failure of finite-difference force calculations in this region in the present work, indicate that accurately capturing physical quantities near L1 generally requires refined or alternative numerical approaches beyond standard methods [11].**
  - _Reference(s):_ [11]


## Mathematical consistency audit

This section audits **symbolic/analytic** mathematical consistency (algebra, derivations, dimensional/unit checks, definition consistency).

**Maths relevance:** light

The paper contains a small set of key analytical definitions (optical depth, force fields, Roche potential, acceleration, mass-flux-based rates, and force-ratio diagnostics) but provides few step-by-step derivations. Internal consistency can be checked mainly at the level of dimensional form, sign conventions, frame/coordinate definitions, and whether diagnostics are mathematically well-defined.

### Checked items

1.  ✔ **Radial optical depth definition** (Sec. 2.2.1, p.3)
    
    - **Claim:** Defines radial optical depth as $\tau(r)=\int_{r}^{\infty} \kappa\rho\, dr'$ to locate the photosphere.
    - **Checks:** definition consistency, dimensional/units sanity
    - **Verdict:** PASS; confidence: medium; impact: minor
    - **Assumptions/inputs:** Opacity $\kappa$ is constant, Integral is along radial coordinate
    - **Notes:** Form is dimensionally consistent if $\kappa$ has area/mass units (or consistent simulation units). Minor ambiguity remains about using $\infty$ vs the finite outer boundary; see separate issue.

2.  ✔ **Photosphere mask criterion** (Sec. 2.2.1, p.3)
    
    - **Claim:** Photosphere mask selects cells with $0.5 < \tau < 2.0$.
    - **Checks:** definition consistency, sanity/limiting cases
    - **Verdict:** PASS; confidence: high; impact: minor
    - **Assumptions/inputs:** $\tau$ is computed consistently on the grid, $\tau$ increases inward
    - **Notes:** A finite $\tau$ band around unity is a coherent analytic definition of a photospheric shell.

3.  ✔ **Stream mask density threshold** (Sec. 2.2.2, p.3)
    
    - **Claim:** Stream requires $\rho > 5\times\rho_{\rm median}(r)$ where $\rho_{\rm median}(r)$ is the median density in a spherical shell at radius $r$.
    - **Checks:** definition consistency
    - **Verdict:** PASS; confidence: high; impact: minor
    - **Assumptions/inputs:** $\rho_{\rm median}(r)$ computed over the full shell at that radius
    - **Notes:** This is mathematically well-defined as a thresholding rule.

4.  ⚠ **Convective plume mass flux** (Sec. 2.3.1, p.3)
    
    - **Claim:** Total mass flux through a plume is $\sum (\rho\,v_r\,dA)$ over plume cells.
    - **Checks:** dimensional/units sanity, symbol consistency
    - **Verdict:** UNCERTAIN; confidence: medium; impact: minor
    - **Assumptions/inputs:** $dA$ corresponds to the surface area element on the photospheric shell, $v_r$ is the normal component to that surface
    - **Notes:** The formula is standard, but $dA$ is not explicitly defined. If plume cells are volumetric rather than a surface tessellation, the correct face area must be specified.

5.  ✔ **Gas pressure-gradient force definition** (Sec. 2.4.1 item 1, p.4)
    
    - **Claim:** Defines gas force as $\mathbf{F}_{\rm gas} = -\nabla p_{\rm gas}$.
    - **Checks:** dimensional/units sanity, symbol consistency
    - **Verdict:** PASS; confidence: high; impact: moderate
    - **Assumptions/inputs:** $\mathbf{F}_{\rm gas}$ is treated as force per unit volume in the momentum equation context
    - **Notes:** $-\nabla p$ is the standard pressure-gradient force density (per volume). Consistent with later use of $a = F_{\rm total}/\rho$.

6.  ⚠ **Radiation force definition via tensor divergence** (Sec. 2.4.1 item 2, p.4)
    
    - **Claim:** Defines radiation force as $\mathbf{F}_{\rm rad} = -\nabla\cdot\mathbf{P}_{\rm rad}$ and sketches how $\nabla\cdot\mathbf{T}$ is computed in spherical coordinates using scale factors.
    - **Checks:** algebra/derivation completeness, coordinate/notation consistency
    - **Verdict:** UNCERTAIN; confidence: low; impact: critical
    - **Assumptions/inputs:** $\mathbf{P}_{\rm rad}$ components are in spherical basis matching $(r,\theta,\phi)$, Implemented divergence includes all geometric terms
    - **Notes:** The provided divergence expression is incomplete (explicitly ends with “$+\ldots$”) and does not allow verification of correct tensor-divergence terms in spherical coordinates. Since $\mathbf{F}_{\rm rad}$ underpins the main conclusion (radiation dominance), missing explicit component formulas block an internal math audit.

7.  ⚠ **Roche potential expression** (Sec. 2.4.1 item 3, p.4)
    
    - **Claim:** Uses $\Phi(r)=-GM_{\rm donor}/|r| - GM_{\rm companion}/|r - r_{\rm companion}| - (1/2)|\omega\times r|^2$ and then $\mathbf{F}_{\rm grav} = -\rho\nabla\Phi$.
    - **Checks:** definition/frame consistency, sign convention sanity
    - **Verdict:** UNCERTAIN; confidence: medium; impact: critical
    - **Assumptions/inputs:** $r$ is defined in a rotating frame, Origin and rotation axis are specified consistently
    - **Notes:** The sign of the centrifugal potential term is consistent with $\Phi$ including $-(1/2)|\omega\times r|^2$. However, the paper states $r$ is “with respect to the donor,” while the centrifugal term generally depends on the position relative to the rotation axis/barycenter; missing frame/origin details prevent verification.

8.  ✔ **Total force and acceleration relation** (Sec. 2.4.2, p.4)
    
    - **Claim:** Defines $F_{\rm total} = F_{\rm gas} + F_{\rm rad} + F_{\rm grav}$ and $a = F_{\rm total}/\rho$.
    - **Checks:** dimensional/units sanity, symbol consistency
    - **Verdict:** PASS; confidence: high; impact: moderate
    - **Assumptions/inputs:** All $F$ terms are force per unit volume
    - **Notes:** Consistent if $F_{\rm gas}$ and $F_{\rm rad}$ are force densities and $F_{\rm grav}$ includes $\rho$. The sign of $a$ follows $F_{\rm total}$ since $\rho>0$.

9.  ✔ **Angle cosine diagnostic** (Sec. 2.4.2, p.4)
    
    - **Claim:** Computes $\cos(\theta) = (\mathbf{F}_{\rm rad}\cdot\vec{v})/(|\mathbf{F}_{\rm rad}||\vec{v}|)$ to assess alignment of radiation force with velocity.
    - **Checks:** algebra sanity, notation consistency
    - **Verdict:** PASS; confidence: high; impact: minor
    - **Assumptions/inputs:** $\vec{v}$ and $\mathbf{F}_{\rm rad}$ are nonzero
    - **Notes:** Formula is correct for the cosine of the angle between two vectors. Notation collides with the spherical coordinate $\theta$ (clarity issue only).

10.  ✔ **Launch-site net outward force criterion** (Sec. 2.5.1, p.5; reiterated Sec. 3.2, p.7)
    
    - **Claim:** Launch requires $(\mathbf{F}_{\rm gas})_r + (\mathbf{F}_{\rm rad})_r + (\mathbf{F}_{\rm grav})_r > 0$ and $v_r > c_s$.
    - **Checks:** logical consistency, dimensional sanity
    - **Verdict:** PASS; confidence: medium; impact: moderate
    - **Assumptions/inputs:** Radial component is taken in the same spherical basis, $c_s$ is the local sound speed
    - **Notes:** If forces are per volume, the sign of radial acceleration matches the sign of the summed radial force density (since $\rho>0$). The $c_s$ definition is not given, but that omission does not create an algebraic contradiction.

11.  ✖ **Radiation-to-gas radial force ratio $R$** (Sec. 2.5.2, p.5; results Sec. 3.2, p.7)
    
    - **Claim:** Defines $R = |\mathbf{F}_{{\rm rad},r}|/|\mathbf{F}_{{\rm gas},r}|$ and classifies sites as gas-dominated ($R<1$) or radiation-dominated ($R>1$); reports $R$ is effectively infinite for all 94 sites.
    - **Checks:** well-posedness (division by zero), definition consistency
    - **Verdict:** FAIL; confidence: high; impact: critical
    - **Assumptions/inputs:** $\mathbf{F}_{{\rm gas},r}$ is not zero (or is handled safely), Absolute values reflect intended dominance metric
    - **Notes:** As defined, $R$ is undefined when $\mathbf{F}_{{\rm gas},r}=0$. Reporting “effectively infinite” $R$ strongly suggests a zero/near-zero denominator; without a stated regularization/tolerance, the ratio and any conclusions drawn from it are not mathematically well-defined.

12.  ⚠ **Integrated L1-crossing rate definition** (Sec. 3.3.2, p.8)
    
    - **Claim:** Defines $\dot{M}_{\rm L1}$ by integrating outward mass flux ($\rho v_r$) across a spherical surface at $r \approx r_{\rm L1}$ to represent mass passing through the L1 gateway.
    - **Checks:** definition consistency, geometric sanity
    - **Verdict:** UNCERTAIN; confidence: medium; impact: critical
    - **Assumptions/inputs:** Surface integral is restricted to the L1 gateway region or otherwise isolates L1 flow, $v_r$ is the appropriate normal component for the chosen surface
    - **Notes:** An integral of $\rho v_r$ over an entire sphere at $r = r_{\rm L1}$ measures net radial outflow through that sphere, not specifically “through L1,” unless the integration is restricted (not stated). This ambiguity affects the main ratio $\dot{M}_{\rm launch}/\dot{M}_{\rm L1}$.

### Limitations

- Audit is based only on the provided PDF text (10 pages) and contains no explicit equation numbering; references are by section and page.
- Key computational formulas are described qualitatively (finite differences, tensor divergence implementation) without explicit component expressions, preventing verification of central operations.
- Several definitions rely on simulation-specific conventions (units, coordinate frame for Roche potential, basis for $\mathbf{P}_{\rm rad}$, sound speed expression) that are not fully specified in the paper text.


## Numerical results audit

This section audits **numerical/empirical** consistency: reported metrics, experimental design, baseline comparisons, statistical evidence, leakage risks, and reproducibility.

Nine internal-consistency checks were performed on reported integers, ranges, and simple derived quantities (products, differences, ratios, percentages). All executed checks passed within the stated tolerances; no numerical inconsistencies were detected in the audited items. Several substantive numeric claims remain unverified because they depend on external CSV catalogs or underlying simulation fields not included in the provided inputs.

### Checked items

1.  ✔ **C1_grid_cell_count** (Page 2, Section 2.1: “($N_\phi$, $N_\theta$, $N_r$) = (1024, 512, 512)$ cells”)
    
    - **Claim:** The simulation grid has dimensions $(N_\phi, N_\theta, N_r) = (1024, 512, 512)$ cells.
    - **Checks:** cheap recomputation (product / magnitude sanity)
    - **Verdict:** PASS
    - **Notes:** Computed total cell count from stated dimensions: $1024\times 512\times 512 = 268,435,456$ cells. No single reported total was provided to compare against.

2.  ✔ **C2_radial_extent_span** (Page 2, Section 2.1: “radial extent … spans from 100 to 3000 Solar Radii”)
    
    - **Claim:** The radial domain spans from $100$ to $3000\, R_\odot$.
    - **Checks:** cheap recomputation (difference / ratio)
    - **Verdict:** PASS
    - **Notes:** Derived span and dynamic range from endpoints: span $= 3000-100 = 2900\, R_\odot$; ratio $= 3000/100=30$.

3.  ✔ **C3_L1_within_domain** (Page 2, Section 2.1 and Page 8, Section 3.3.2: “L1 … at $\sim 1074$ Solar Radii” and domain 100–3000 $R_\odot$)
    
    - **Claim:** The L1 point at approximately $1074\, R_\odot$ lies within the radial domain $100$–$3000\, R_\odot$.
    - **Checks:** range containment
    - **Verdict:** PASS
    - **Notes:** Containment check using nominal value: $100 \leq 1074 \leq 3000$ is true.

4.  ✔ **C4_L1_vicinity_fits_domain** (Page 3, Section 2.2.3: “within a radius of $100$ Solar Radii from … the L1 point” plus $r_{\rm L1}\approx 1074\, R_\odot$ and domain max $3000\, R_\odot$)
    
    - **Claim:** The spherical ROI around L1 with radius $100\, R_\odot$ fits within the simulation radial extent on the outer side ($r_{\rm L1} + 100 \leq 3000$).
    - **Checks:** range containment (outer bound)
    - **Verdict:** PASS
    - **Notes:** Outer-side check: $1074 + 100 = 1174 \leq 3000$ is true.

5.  ✔ **C5_L1_vicinity_inner_bound** (Page 3, Section 2.2.3: ROI radius $100\, R_\odot$ around $r_{\rm L1}\approx 1074\, R_\odot$; domain min $100\, R_\odot$)
    
    - **Claim:** The spherical ROI around L1 with radius $100\, R_\odot$ does not go inside the simulation’s inner radial boundary ($r_{\rm L1} - 100 \geq 100$).
    - **Checks:** range containment (inner bound)
    - **Verdict:** PASS
    - **Notes:** Inner-side check: $1074 - 100 = 974 \geq 100$ is true.

6.  ✔ **C6_top10percent_updraft_count** (Page 3, Section 2.3.2: “The top 10\% of updrafts… were selected” and Page 5, Section 3.1: “identified 222 distinct convective updraft plumes.”)
    
    - **Claim:** If there are 222 updraft plumes, selecting the top 10\% implies about 22 (or 23) updrafts selected, depending on rounding.
    - **Checks:** percentage-to-count conversion
    - **Verdict:** PASS
    - **Notes:** Computed 10\% of 222 $= 22.2$; plausible integer selections include floor$=22$ and ceil$=23$ (round-to-nearest gives 22).

7.  ✔ **C7_mass_ratio_8p5_from_rates** (Page 8, Section 3.3.1–3.3.2: $\dot{M}_{\rm launch} \approx 9.79$ and $\dot{M}_{\rm L1} \approx 1.15$; plus text “approximately $8.5$ times greater”)
    
    - **Claim:** $\dot{M}_{\rm launch}$ is approximately $8.5$ times greater than $\dot{M}_{\rm L1}$, given $\dot{M}_{\rm launch} \approx 9.79$ and $\dot{M}_{\rm L1} \approx 1.15$.
    - **Checks:** ratio check
    - **Verdict:** PASS
    - **Notes:** Computed ratio $9.79/1.15 = 8.5130$, consistent with the claim “$\sim 8.5\times$” within the allowed relative tolerance.

8.  ✔ **C8_inefficiency_fraction_from_ratio** (Page 9, Section 3.4 bullet 4: “Inefficient Instantaneous Transfer: A substantial fraction (approximately 88.5” (truncated) and Page 8 ratio discussion ($8.5\times$))
    
    - **Claim:** Given the stated discrepancy ($\dot{M}_{\rm launch} \approx 9.79$, $\dot{M}_{\rm L1} \approx 1.15$), the implied fraction of launched mass not crossing L1 is $1 - (\dot{M}_{\rm L1} / \dot{M}_{\rm launch})$.
    - **Checks:** derived fraction consistency
    - **Verdict:** PASS
    - **Notes:** Computed non-transferred percent $= 100\times(1-1.15/9.79) = 88.2533\%$, which is within $\pm 1.0$ percentage point of the stated $\sim 88.5\%$.

9.  ✔ **C9_launch_sites_all_radiation_dominated_count** (Page 7, Section 3.2: “This rigorous identification process yielded 94 distinct launch sites… 100\% … dominated by radiation pressure… for all 94 sites”)
    
    - **Claim:** All 94 identified supersonic launch sites are radiation-dominated (100\%).
    - **Checks:** percentage vs counts
    - **Verdict:** PASS
    - **Notes:** Exact consistency: 100\% of 94 equals 94, matching the stated count.

### Limitations

- Only parsed text pages were provided; referenced CSV catalogs (convective_plume_catalog.csv, stream_clump_catalog.csv, launch_site_catalog.csv) and the underlying simulation HDF5 data are not available here, preventing recomputation of most reported statistics.
- Figures are present as images; the audit avoids extracting numeric values from plots or image pixels as requested.
- Several numeric claims use approximate language ($\approx$, ‘over’), so checks can only validate internal arithmetic consistency, not scientific correctness.
