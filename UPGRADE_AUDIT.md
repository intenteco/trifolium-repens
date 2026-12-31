# Asset Upgrade & Publication Audit — `trifolium-repens`

- **Local Path:** `<workspace>/eco-intent\trifolium-repens`
- **Target GitHub Repository:** `https://github.com/intenteco/trifolium-repens` (**NOT ON GITHUB**)
- **Asset Family:** `flora_groundcover_herb`
- **Assigned Execution Batch:** **Wave 1 — IntentEco Groundcover & Catalog Taxa Completion**
- **Involves Human Beings (`selfhood.n3` / `agency.n3`):** `False`
- **Synth `0.0.41.22` `verify-outputs` Status:** `fail`
- **Active `webizen-website` References:** `data/ewm/places/se-australia-catchment.json`, `data/ewm/places/se-australia-catchment.ttl`, `data/ewm/species-catalog.ttl`

---

## 1. Current Container, Geometry & Binary State

| Deliverable / Check | Present / Value | Notes |
| :--- | :--- | :--- |
| **`.hmc` Container (`QBDL` v1)** | `1` file(s) | `trifolium-repens.hmc` (`5.25 MiB`, `19` entries, valid=`True`) |
| **Streaming LODs (`dist/lods/*.10d`)** | `3` file(s) | Target: `lod0`, `lod1`, `lod2` (+ `rhizosphere` for flora) |
| **Compiled `.q42` Vaults** | `index.q42, taxon.q42, trifolium-repens-gtop.q42` | Target: `index.q42` + `taxon.q42` |
| **Matter `.m64` / Field `.emf` / Audio `.qac`** | `m64=1`, `emf=1`, `qac=0` | Bidirectionally coupled physical & spectral sidecars |
| **VibeScript Recipe (`trifolium-repens.vibe`)** | `264` morphism calls (`23` distinct) | `actuation.vibe` present: `True` |
| **Git State** | `init=True`, `commits=0`, `dirty=10` | Remote: `https://github.com/intenteco/trifolium-repens.git` |

### Binary `.10d` Envelope Inspection

| `.10d` File | Header | Verts / Tris | Metric AABB (`min` -> `max` m) | Diag (m) | `HOLO` `0x0306` | `MSTR` `0x0304` | `CBLD` `0x0305` | `MAT4` / `UV01` / `SKL` |
| :--- | :---: | :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| `trifolium-repens-pbr.10d` | `v2` | `2082` / `3200` | `[-0.2589, -0.0538, -0.297]` -> `[0.2782, 0.1739, 0.2935]` | `0.8301` | `True` | `True` | `True` | `MAT=True, UV=True, SKL=SKL2, EONT=True` |
| `trifolium-repens-skinned.10d` | `v2` | `2082` / `3200` | `[-0.2589, -0.0538, -0.297]` -> `[0.2782, 0.1739, 0.2935]` | `0.8301` | `True` | `True` | `True` | `MAT=True, UV=True, SKL=SKL1, EONT=False` |
| `trifolium-repens.10d` | `v2` | `2082` / `3200` | `[-0.2589, -0.0538, -0.297]` -> `[0.2782, 0.1739, 0.2935]` | `0.8301` | `True` | `True` | `True` | `MAT=True, UV=True, SKL=SKL2, EONT=True` |

---

## 2. Ontological, SHACL/N3 & W3C Solid Alignment Status

- **`manifest.q42.yaml` (`yaml-ld-q42` v2):** `True` | **`L0`–`L6` Strata:** `True` (`L6_QuantumPhysics`: `True`)
- **10D Coordinates:** `False` | **3 Delivery Profiles (`film`/`open_world_game`/`cartoon`):** `True` | **Component/Organ BOM:** `False`
- **N3Logic (`.n3`) Files:** `2` | **SHACL (`shapes.shacl.ttl`) Files:** `1` | **ShEx (`.shex`) Files:** `0` | **Legacy OWL Axioms Present:** `False`
- **QUDT Physical Units:** `True` | **Human-Being Grounding (`selfhood.n3` / `agency.n3`):** `False` | **W3C Solid Exit Metadata:** `False`
- **Google Colab High-RAM Ontology Burst Candidate (`synth colab`):** `True` *(strictly native QualiaDB/Synth runtime, `disallow_third_party_rdf_engines: true`)*

### Recommended External Ontology Bindings (`<workspace>/lod-cloud\lod-q42-ontology-index.jsonld`)
- **`agrovoc`** (*AGROVOC*, tier `T2_ArchiveOrOboStep`, direct RDF/N3/SHACL, **Colab High-RAM Burst**)
- **`bioportal-ncbitaxon`** (*NCBI organismal classification*, tier `T1_DirectQ42Ready`, migrate OWL -> SHACL+N3, **Colab High-RAM Burst**)
- **`bioportal-po`** (*Plant Anatomy*, tier `T1_DirectQ42Ready`, migrate OWL -> SHACL+N3)
- **`bioportal-envo`** (*Environment Ontology*, tier `T1_DirectQ42Ready`, migrate OWL -> SHACL+N3)
- **`geonames-semantic-web`** (*GeoNames Semantic Web*, tier `T1_DirectQ42Ready`, direct RDF/N3/SHACL, **Colab High-RAM Burst**)

---

## 2B. Semantic Spatial, Horizon & Boundary Description (`GTOP` `0x0300` + `RCC8` `.q42` + `.m64`)

- **Current `GTOP` (`0x0300` Geometry-Topology Complex) in `.10d`:** `False` | **Primary Terrain/Hydrology Substrate:** `False`
- **Role in Spatial Scripting:** Botanical Spatial & Ecological Boundary Descriptor — binds subterranean root-zone competition, trunk collision, canopy microclimate shade volume, and fauna/harvester interaction anchors.

### Required Structured Boundary, Horizon & Socket Contracts
- **Subterranean Root-Plate & Mycorrhizal Envelope (`RCC8` + `.m64` Coupling):** radial root-crown footprint, required rootable soil depth window `[h_bedrock(x,z) + eps, h_terrain(x,z) - d_min(s)]`, and Common Mycorrhizal Network (`CMN`) rhizosphere exchange radius.
- **Basal Collar & Stem Collision Boundary:** exact `(0, h_terrain(x0,z0), 0)` ground-contact ring, trunk DBH obstacle cylinder for `navigate_funnel_orca` / XPBD collision, and maximum slope-stability overturning moment (`MN*m`).
- **Canopy Drip-Line & Microclimate Volume (`GTOP` 3-cell + `.emf`):** 3D crown envelope projecting photosynthetically active radiation (`PAR`) shade, windbreak shelter factor, and leaf-litter deposition zone onto underlying terrain cells.
- **Fauna & Harvester Semantic Socket Graph (`GTOP` `0x0300` 0/1-cells):** tagged `perchable_bough` segments (with diameter & load limit for birds/arboreal marsupials), `nectar_flower_cluster` / `harvestable_fruit` nodes, and `hollow_refuge` cavities.

---

## 2C. Responsive `.q42` Environmental Logic, Online Botany Datasets, Variants & Foliage Architecture

- **Responsive Interaction Vault (`SLG-VM` `N3Logic` inside `.hmc`):** `dist/taxon.q42` (currently has `N3Logic` rules: `True`)
- **Multi-Variant `TwinFamilyManifest` (`variant_matrix.rs`) Present:** `True` | **`PROC` (`SectionType=18`) Procedural Seed Section:** `True`
- **Variant & Seeded Diversity Target:** Pack `TwinFamilyManifest` (`variant_matrix.rs`) inside `dist/trifolium-repens.hmc` across (`BiologicalPhenotype::Hermaphroditic` / `Monomorphic` (plus separate staminate/pistillate floral morph states)) × `LifecycleStage::{SeedOrSpore, Juvenile (seedling/sapling — e.g. glaucous opposite sessile juvenile foliage in Eucalyptus), Adult (reproductive mature crown), Senescent ('old' veteran hollow-bearing / staghorn crown), Deceased (standing stag / dry litter)}` + **Multi-Seed Procedural Cohort (`procedural_seed: u64` + `PROC` `SectionType=18` + `SSM1`)** so placed plants never repeat as identical clones (replacing single slug-seeded static bake).

### Declarative Cross-Entity & Responsive Environment Rules (`.q42` + `actuation.vibe`)
- **Walk-Through Elastic Parting & Trampling Rule (`N3Logic` in `taxon.q42`):** When any actor (`NaturalPerson`, `Macropus`, `Vombatus`, `Rover4WD`) overlaps the tussock/rosette `GTOP` envelope (`RCC8:PO`), compute tangential contact impulse from actor velocity & mass -> bend `SKL2`/`HOLO` culms radially away from foot/wheel contact with viscoelastic recovery (`tau_recover = 1.8..4.5 s`), or blend `MRP1` `trampled_mat` morph if cumulative shear exceeds turf yield.
- **Herbivore Grazing, Defoliation Morph & Regrowth Rule (`TrophicGrazingRule` in `taxon.q42`):** When a compatible grazer (`macropus-giganteus`, `wallabia-bicolor`, `vombatus-ursinus`) invokes `action.forage_graze` (`canGrazeTaxon` match + `edible_biomass_g > stubble_floor_g`), synchronize paired `forage_graze_bite` + `grass_bite_tug` clips, blend `MRP1` `intact_culm -> grazed_stubble_bite`, transfer QUDT `kJ` + moisture to grazer `InstanceState64`, and schedule thermal-time (`GDD` + `.m64` soil moisture + `.emf` PAR) culm regrowth.
- **Wind Wave, Frost/Drought Curing & Seed Dispersal (`N3Logic` + `.emf`/`.m64`):** Propagate travelling gust waves across grassland cohorts, shift chlorophyll -> dry straw (`c_dry`) under `.m64` soil moisture deficit, and trigger epizoochorous/anemochorous seed release (`Austrostipa` awns / `Taraxacum` pappus).

### Online Botany / Biodiversity Dataset Enrichment (`bookmarks=7`, `cached_ala_gbif=True`, `in_ontology=False`)
- **APNI / APC (`id.biodiversity.org.au`):** Canonical Australian Plant Census taxon concept IRI, authorship, basionym/synonymy, and native/naturalised status.
- **AusTraits (`austraits.org`, CC-BY 4.0):** Measured quantitative morphological & physiological traits (`leaf_length_mm`, `leaf_width_mm`, `specific_leaf_area_m2_kg`, `plant_height_m`, `wood_density_g_cm3`, `rooting_depth_m`, `seed_mass_mg`, `photosynthetic_pathway`, `fire_resprouting_capacity`, `flowering_months`) replacing hand-estimated generator numbers.
- **Atlas of Living Australia (`api.ala.org.au`) & GBIF (`api.gbif.org`):** Biocache occurrence density, IBRA bioregion & elevation envelope, and state distribution facets.
- **World Flora Online (`WFO`) + VicFlora / PlantNET / EUCLID + TERN (`w3id.org/tern`) + BioPortal (`PO`, `FLOPO`, `ENVO`):** Organ-level anatomical terms, phenology stages, and soil/habitat niche predicates.

### Botanical Terminal Branchlet, Petiole & Foliage Translation Diagnosis
- **Unrotated `instance_on_points` Leaf Scatter:** `True` | **Monolithic `realize_instances` Flatten:** `True` | **Two-Tier `AREF`+`INST` Sprays:** `False`
- **Gap Identified:** `instance_on_points` is invoked with `points` + `scales` ONLY (no `rotations` / branch-tangent frames), causing single leaves to hang parallel in mid-air like unoriented confetti instead of radiating along shoots.
- **Gap Identified:** `realize_instances` flattens all leaves into static monolithic `foliage_layer_*` meshes (bloating `.hmc` to 30–47 MiB) instead of Two-Tier `AREF` (`0x0301`) + `INST` (`0x0303`) instanced branched leaf-sprays.
- **Gap Identified:** Bypasses the Rust botanical engines (`biosphere-authoring-forge::botanical_junction::weld_multi_junction` Da Vinci pipe-model $r^n = \sum r_i^n$ + `qualia.botany.step_fspm_vascular_and_leaf` phyllotaxis, petiole twist & Murray's-law venation + `foliage_aggregate::cluster_foliage_aggregate_lods`), stopping woody geometry at coarse capped tubes (`caps: true`) without terminal branchlet -> twiglet -> petiole -> lamina sub-branching.
- **Target Remediation Pipeline:** 1) Generate continuous bifurcating woody hierarchy (`trunk -> primary_bough -> secondary_limb -> tertiary_branchlet -> terminal_shoot_twiglet`) welded with `botanical_junction::weld_multi_junction` (pipe-model radii, zero floating/capped cylinder gaps); 2) Author 4–8 reusable **Terminal Branchlet Spray Archetypes** (each an articulated fine twiglet + phyllotactic petioles + curved/falcate/compound veined leaf blades + buds/capsules driven by `qualia.botany.step_fspm_vascular_and_leaf` and AusTraits `leaf_length`/`leaf_width`/`droop`); 3) Instance sprays at terminal shoot tips with full **PGA Motor tangent/azimuth/gravitropic rotations** via `qualia.manifold.compose_assembly_10d` (`AREF` `0x0301` + `INST` `0x0303` + `SSM1`); 4) Build 6-tier silhouette-preserving stochastic foliar cards via `cluster_foliage_aggregate_lods` + `synthesize_prospect_leaf_emf` two-sided backlit translucency.

---

## 3. Rigging, Animation, Runtime Scripting, Triggers/Macros & Tiny-LLM (`p64`) Readiness

- **Current `.10d` Binary Sections:** `SKL1/SKL2=True` | `EONT (SectionType 17 Affordance Table)=True` | `MRP1 Morphs=True`
- **Current `source/actuation.vibe` State:** `substantive_curves` (`2756 B`, canonical `on_tick`/`on_trigger`/`on_macro` hooks=`False`)
- **Required Rigging & Articulation:** Dual Above- & Below-Ground Botanical `SKL2` Rig: (A) **Subterranean Fibrous/Rhizomatous Root-Crown Skeleton (`SKL2` + Micro-Slope Boundary Clamp):** articulated `rhizome_crown` -> radial `fibrous_root_fan_0..5` chains (`compile_skl2_rig` + `solve_two_bone_ik`) constrained to `y_joint + r <= h_terrain(x, z) - 0.02 m` and `>= h_bedrock(x, z)` so sloped embankments and X-ray `rhizosphere` views never expose floating roots. (B) **Above-Ground Canopy Rig:** `root_collar_anchor` (`(0, h_terrain(x0,z0), 0)`, XPBD overturning moment coupling) -> `trunk_primary` (`k=1`) -> `scaffold_boughs` (`k=2`) -> `twigs_lamina_flutter` (`k>=3`, `HOLO` `0x0306` harmonic modes $\omega_k, \zeta_k$), plus `MRP1` phenology morphs (`bud_to_anthesis`, `drought_wilting_curl`, `epicormic_resprout`).
- **Required Animation Clips / Blendspaces (`ABSM` / `NLA`):** `root_plate_slope_and_strata_conform_ik (`on_spawn` -> `IOVR`)`, `wind_calm_breeze_sway`, `wind_gust_storm_deflection_and_root_tension_xpbd`, `seasonal_anthesis_flowering_morph`, `drought_hydraulic_closure_curl`, `fauna_perch_or_harvest_branch_impulse`

### Required Event Triggers (`IntentBus` / `DirectSpaceState` / Environmental)
- `trigger.terrain_slope_or_erosion_update (`h_terrain(x,z)` / `.m64` horizon change -> re-solve subterranean `SKL2` root-chain IK within `[h_bedrock + eps, h_terrain - d_min]`)`
- `trigger.wind_gust_impulse (local wind vector > threshold -> excite `HOLO`/XPBD bough sway & transfer overturning moment into `SKL2` sinker/lateral root tension)`
- `trigger.soil_moisture_xylem_stress (`xylem_mpa < -2.2` from `.m64` soil -> drive stomatal closure, `drought_curl` morph & deep phreatophytic taproot hydraulic lift)`
- `trigger.pollinator_or_harvester_contact (fauna/human interaction -> branch impulse + fruit/seed `EONT` yield affordance)`
- `trigger.fire_thermal_pulse (`.emf` radiant flux -> char state + subterranean lignotuber/rhizome survival + post-fire epicormic resprout)`

### Required Multi-Step Composable Macros (SHACL-Gated)
- `macro.conform_roots_to_sloped_terrain: sample `h_terrain(x,z)` & `.m64` SLGA bedrock/water-table around `(x0,z0)` -> solve `SKL2` lateral/sinker/taproot DCA IK -> validate SHACL `y_joint + r <= h_terrain - d_min` -> seal `IOVR` instance motors`
- `macro.seasonal_phenology_step: advance ontogeny/age -> scale allometric root/crown `DevelopmentalKeyframeRecord` -> blend `MRP1` floral/fruit morphs -> update `.emf` canopy shade`
- `macro.cooperative_selective_harvest (where applicable): check SHACL stewardship quota -> play harvest impulse -> decrement harvestable fruit count`

### Future Tiny-LLM (`.p64`) Preparation Contract *(Interface Prep Only — Model Weights Separate)*
- **EONT & AI Tool Projection:** Invoke `qualia.twin.evaluate_ethogram_and_entity_affordance` with `export_ai_tools: true` so every `AffordanceBinaryRecord` (`action_id`, preconditions, state deltas, `animation_clip_id`) exports a deterministic tool/macro descriptor.
- **Governed Token Decoding (`infer.decode.governed_token_step`):** Pin stable 64-bit `action_id` & `macro_id` symbols in `ontology/*.n3` so a future tiny `.p64` model (`infer.decode.governed_token_step`) selects only valid, grammar-constrained action/macro IDs — never raw joint floats.
- **Compact Observation Slot Summary:** Expose `summarize_observation(instance_state_64)` in `source/actuation.vibe` emitting <= 16 named semantic slots (< 128 tokens) for tiny-LLM context windows.
- **Closed-World SHACL + Deontic Firewall:** Gate every LLM-proposed trigger/macro through `shacl_credential_gate` + `deontic_govern` (`qualia-agency.shacl.ttl`) before `QualiaPortal` executes any `SKL2` motor or port mutation.

---

## 4. Required Updates Before Initial Release (`10` Items)

1. [ ] **[1:1 SI Metric Scale Mismatch (`DTA-ID-05`)]** Manifest declares diagonal `~0.22 m`, but `trifolium-repens-skinned.10d` AABB diagonal is `0.8301 m` (extents `[0.5372, 0.2277, 0.5905] m`). Disable unit-cube normalization and preserve true 1:1 metre coordinates.
2. [ ] **[Structured Semantic Spatial & Boundary Description (`GTOP` `0x0300` + `RCC8` `.q42`)]** Seal anchored `GTOP` geometry-topology graph (`qualia.topology.harbour_gtop_geometry_graphs`, currently `GTOP=False`) + `RCC8`/situated spatial predicates (`qualia.q42.encode_spatial_predicates_and_situated_place_time`) encoding footprints, horizon/enclosure boundaries, clearance zones, NavMesh portals, and 3D socket anchors for deterministic VibeScript/SHACL scripting.
3. [ ] **[Online Botany & Biodiversity Dataset Ingestion (`taxon.q42`)]** Harvest & compile authoritative quantitative traits, phenology, and taxonomy from online datasets (`AusTraits` CC-BY 4.0 measured leaf/height/root/wood/fire traits, `APNI/APC`, `ALA Biocache`, `GBIF`, `WFO`, `Plant Ontology` `PO`/`FLOPO`) into `ontology/taxon.n3` + `traits-provenance.n3` -> `dist/taxon.q42` (backbone IRIs present: `True`, bookmarks pinned: `7`, cached ALA/GBIF JSON: `True`).
4. [ ] **[Terminal Branchlet Sub-Branching & Foliage Architecture Overhaul]** Replace unrotated/flattened `instance_on_points` + `realize_instances` leaf clouds with welded pipe-model terminal twiglets (`weld_multi_junction`), phyllotactic petiole-and-lamina spray archetypes (`qualia.botany.step_fspm_vascular_and_leaf`), PGA-oriented Two-Tier `AREF`+`INST` instancing (`compose_assembly_10d`), 6-tier `cluster_foliage_aggregate_lods`, and `PROSPECT` two-sided leaf translucency.
5. [ ] **[Sloped-Terrain Subterranean Root-Skeleton Boundary Gate (`SKL2` + `.m64` + SHACL)]** Author SHACL shape & `actuation.vibe` `on_spawn` DCA IK solver enforcing `y_joint + r <= h_terrain(x, z) - d_min(s)` and `y_joint - r >= h_bedrock(x, z) + eps` across all radial lateral, sinker, and taproot `SKL2` chains (writing per-instance slope-adapted joint motors to `IOVR` `0x0302`, with explicit SHACL exception only for `bank_erosion_undercut`).
6. [ ] **[Runtime Scripting & Macros (`source/actuation.vibe`)]** Upgrade `actuation.vibe` (currently `substantive_curves`, `2756 B`) to implement `on_spawn`, `on_tick`, `on_trigger`, `on_macro`, and `summarize_observation` driving `SKL2` clips `['root_plate_slope_and_strata_conform_ik (`on_spawn` -> `IOVR`)', 'wind_calm_breeze_sway', 'wind_gust_storm_deflection_and_root_tension_xpbd']`.
7. [ ] **[Tiny-LLM (`.p64`) Readiness Contract]** Project `export_ai_tools: true` (`qualia.twin.evaluate_ethogram_and_entity_affordance`) + grammar-constrained `action_id`/`macro_id` lexicon and SHACL/deontic firewall hooks so a future tiny `.p64` model can safely trigger macros without re-authoring the asset.
8. [ ] **[10D Coordinates]** Add `coordinates_10d: [q, v, w, x, y, z, t, alpha, mu, sigma]` in `manifest.q42.yaml`.
9. [ ] **[Hierarchical Component/Organ BOM]** Populate `components:` (for `poiesis`) or `organs:`/`anatomical_parts:` (for `intenteco`) with distinct part DIDs (`REQ-MADE-001`).
10. [ ] **[Create & Push GitHub Repo]** Create `https://github.com/intenteco/trifolium-repens` and push clean `main` commit (currently `0` local commits, `10` uncommitted paths).

## 5. Desirable / High-Grade Enhancements (`3` Items)

1. [ ] **[ShEx ShapeMap (`shapes.shex`)]** Add Stage-1 ShEx shapes (`ontology/shapes.shex`) for BioPortal/LOD `owl:Thing` pruning and `@<LoadedHmcPayload> OR @<WireframeStub>` streaming validation.
2. [ ] **[W3C Solid Exit Strategy Metadata]** Add W3C Solid Pod export mappings (`solid:TypeIndex`, `acp:AccessControl`, lossless `.q42` <-> `.ttl`/`.nq` roundtrip provenance) aligned with `lod-cloud/solid_exit_exporter.py`.
3. [ ] **[193-Row Deliverable Dossier (`dossier/claims.json`)]** Populate/refresh pinned catalogue `2026-10-24.2` deliverable ledger (`model-completion-claims.md`).

---

## 6. Morphisms Currently Invoked in Source `.vibe`

`hypermedia.electromagnetics.compile_emf`, `hypermedia.electromagnetics.render_spectral_slice`, `hypermedia.electromagnetics.synthesize_prospect_leaf_emf`, `hypermedia.geodesy.compile_m64`, `hypermedia.kinetics.bind_skin_and_morphs`, `hypermedia.kinetics.compile_skl2_rig`, `hypermedia.kinetics.step_cartoon_kinetics`, `hypermedia.manifold.compile_10d_pbr`, `hypermedia.manifold.evaluate_field`, `hypermedia.manifold.instance_on_points`, `hypermedia.manifold.loft`, `hypermedia.manifold.realize_instances`, `hypermedia.manifold.revolve`, `hypermedia.manifold.simplify`, `hypermedia.manifold.sweep_assembly_profile`, `hypermedia.radiance.encode_rgba_png`, `hypermedia.surface.compile_bsdf_graph`, `hypermedia.surface.compute_mikktspace`, `hypermedia.surface.pack_pbr_set`, `hypermedia.surface.synthesize_maps`, `hypermedia.surface.unwrap_slim`, `qualia.manifold.compile_ssm1_and_eont_affordances`, `qualia.topology.harbour_gtop_geometry_graphs`
