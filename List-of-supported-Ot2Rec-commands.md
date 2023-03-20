| Ot2Rec Command | Description |
|---|---|
| `o2r.new` | Creates a new Ot2Rec project. |
| `o2r.mc.new` | Start a new motioncor2 job + collect input parameters |
| `o2r.mc.run <proj_name>` | Run the motioncor2 job |
| `o2r.excludebadtilts.new` | Start a new excluding bad tilts automatically job by grey value percentiles + collect input parameters (experimental) |
| `o2r.excludebadtilts.run <proj_name>` | Run automatic bad tilts exclusion. Use `--dryrun` to just generate the tilts list to be excluded in yaml form. (experimental) |
| `o2r.recombinebadtilts <proj_name>` | Recombine excluded bad tilts (experimental) |
| `o2r.ctffind.new` | Start a new ctffind4 job |
| `o2r.ctffind.run <proj_name>` | Run a ctffind4 job |
| `o2r.ctfsim.run <proj_name>` | Run a ctfsim job (experimental) |
| `o2r.imod.align.new` | Start a new IMOD alignment job |
| `o2r.imod.align.stacks <proj_name>` | Create the .st and .rawtlt files from motion corrected images. |
| `o2r.imod.align.run <proj_name>` | Run the IMOD alignment job |
| `o2r.imod.align.new_ext` | Start IMOD alignment if .st and .rawtlt files already available |
| `o2r.imod.align.run_ext` | Run IMOD alignment if .st and .rawtlt files already available |
| `o2r.imod.align.stats <proj_name>` | Get IMOD alignment statistics, required for `o2r.report` |
| `o2r.imod.recon.new` | Start IMOD reconstruction job |
| `o2r.imod.recon.run <proj_name>` | Run IMOD reconstruction job |
| `o2r.savu.recon.new` | Start Savu reconstruction job (deprecated) |
| `o2r.savu.recon.run <proj_name>` | Run Savu reconstruction job (deprecated) |
| `o2r.aretomo.new` | Start AreTomo job |
| `o2r.aretomo.run <proj_name> <aretomo_mode>` | Run AreTomo job. Aretomo mode 0 = alignment only, mode 1 = recon only, mode 2 = align + recon, e.g., to align + recon proj name TS: `o2r.aretomo.run TS 2` |
| `o2r.deconv.run <proj_name>` | Run RedlionFish deconvolution (experimental) |