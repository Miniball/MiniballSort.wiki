The final histogram file has several directories of histograms. Some may be absent if the corresponding Histograms option is turned off:

   * `Timing`
      * `ebis_td_gamma` - Gamma-ray time with respect to EBIS
      * `ebis_td_particle` - Particle time with respect to EBIS
      * `gamma_particle_td` - Gamma-ray - Particle time difference
      * `gamma_particle_E_vs_td` - Gamma-ray - Particle time difference versus gamma-ray energy
      * `gamma_particle_td_sec`<i>i</i> - Gamma-ray - Particle time difference for CD sector <i>i</i> = 0, 1, 2, 3
      * `gamma_particle_E_vs_td_sec`<i>i</i> - Gamma-ray - Particle time difference versus gamma-ray energy for CD sector <i>i</i> = 0, 1, 2, 3
      * `gamma_gamma_td` - Gamma-ray - Gamma-ray time difference
      * `gamma_electron_td` - Gamma-ray - Electron time difference
      * `electron_electron_td` - Electron - Electron time difference
      * `electron_particle_td` - Electron - Particle time difference
      * `particle_particle_td` - Particle - Particle time difference
   * <nop>`GammaRaySingles`
      * `gE_singles` - Gamma-ray energy singles
      * `gE_singles_ebis` - Gamma-ray energy singles EBIS on-off
      * `gE_singles_ebis_on` - Gamma-ray energy singles EBIS on
      * `gE_singles_ebis_off` - Gamma-ray energy singles EBIS off
      * `gE_singles_dc` - Gamma-ray energy singles, Doppler corrected for unscattered beam
      * `gE_singles_dc_ebis` - Gamma-ray energy singles, Doppler corrected for unscattered beam, EBIS on-off
      * `aE_singles` - Gamma-ray energy with addback singles
      * `aE_singles_ebis` - Gamma-ray energy with addback singles EBIS on-off
      * `aE_singles_ebis_on` - Gamma-ray energy with addback singles EBIS on
      * `aE_singles_ebis_off - Gamma-ray energy with addback singles EBIS off
      * `aE_singles_dc` - Gamma-ray energy with addback singles, Doppler corrected for unscattered beam
      * `aE_singles_dc_ebis` - Gamma-ray energy with addback singles, Doppler corrected for unscattered beam, EBIS on-off
      * `gamma_xy_map_forward` - Gamma-ray X-Y hit map (forward: z &gt; 0)
      * `gamma_xy_map_backward` - Gamma-ray X-Y hit map (backwards: z &lt; 0)
      * `gamma_xz_map_left` - Gamma-ray X-Z hit map (left: y &lt; 0)
      * `gamma_xz_map_right` - Gamma-ray X-Z hit map (right: y &gt; 0)
      * `gamma_theta_phi_map` - Gamma-ray &theta;-&phi; hit map
   * <nop>`CoincidenceMatrices`
      * `gE_gE` - Gamma-ray coincidence matrix
      * `gE_gE_ebis_on` - Gamma-ray coincidence matrix EBIS on
      * `aE_aE` - Gamma-ray addback coincidence matrix
      * `aE_aE_ebis_on` - Gamma-ray addback coincidence matrix EBIS on
   * <nop>`ElectronSingles`
      * `eE_single` - Electron energy singles
      * `eE_singles_ebis` - Electron energy singles EBIS on-off
      * `eE_singles_ebis_on` - Electron energy singles EBIS on
      * `eE_singles_ebis_off` - Electron energy singles EBIS off
      * `electron_xy_map` - Electron X-Y hit map (&theta; < 90)
   * <nop>`ParticleSpectra`
      * `pE_theta` - Particle energy singles
      * `pE_theta_coinc` - Particle energy in coincidence with a gamma ray
      * `pE_theta_ejectile` - Particle energy singles, gated on ejectile
      * `pE_theta_recoil`   Particle energy singles, gated on recoil
      * `pE_theta_2p_ejectile` - Particle energy singles, gated on ejectile with 2-particle condition
      * `pE_theta_2p_recoil` - Particle energy singles, gated on recoil with 2-particle condition
      * `pE_theta_sec<i>i</i>` - Particle energy singles for sector <i>i</i> = 0, 1, 2, 3
      * `pE_theta_coinc_sec<i>i</i>` - Particle energy in coincidence with a gamma ray for sector <i>i</i> = 0, 1, 2, 3
      * `pE_theta_ejectile_sec<i>i</i>` - Particle energy singles, gated on ejectile for sector <i>i</i> = 0, 1, 2, 3
      * `pE_theta_recoil_sec<i>i</i>` - Particle energy singles, gated on recoil for sector <i>i</i> = 0, 1, 2, 3
      * `pE_dE_<i>i</i>` - Particle energy total versus energy loss for CD <i>i</i> = 0 (forward), 1 (backward).
      * `pE_dE_<i>i</i>_coinc` - Particle energy total versus energy loss for CD<i>i</i> = 0 (forward), 1 (backward), coincident with a gamma-ray
      * `pE_dE_<i>i</i>_cut` - Particle energy total versus energy loss for CD <i>i</i> = 0 (forward), 1 (backward), after transfer cut applied
      * `pE_dE_<i>i</i>_<i>j</i>` - Particle energy total versus energy loss for CD <i>i</i> = 0 (forward), 1 (backward), sector <i>j</i> = 0, 1, 2, 3
      * `pE_dE_<i>i</i>_<i>j</i>_coinc` - Particle energy total versus energy loss for CD <i>i</i> = 0 (forward), 1 (backward), sector <i>j</i> = 0, 1, 2, 3, coincident with a gamma-ray
      * `pE_dE_<i>i</i>_<i>j</i>_cut` - Particle energy total versus energy loss for CD <i>i</i> = 0 (forward), 1 (backward), sector <i>j</i> = 0, 1, 2, 3, after transfer cut applied
      * `pBeta_theta_ejectile`   Reconstructed ejectile velocity
      * `pBeta_theta_recoil`   Reconstructed recoil velocity
      * `particle_xy_map_forward` - Particle X-Y hit map (&theta; &lt; 90)
      * `particle_xy_map_backward` - Particle X-Y hit map (&theta; &gt; 90)
      * `particle_theta_phi_map` - Particle &theta;-&phi; hit map
   * <nop>`GammaRayParticleCoincidences`
      * `gE_prompt` - Gamma-ray energy in prompt coincide with any particle
      * `gE_prompt_1p` - Gamma-ray energy in prompt coincide with just 1 particle
      * `gE_prompt_2p` - Gamma-ray energy in prompt coincide with 2 particles
      * `gE_random` - Gamma-ray energy in random coincide with any particle
      * `gE_random_1p` - Gamma-ray energy in random coincide with just 1 particle
      * `gE_random_2p` - Gamma-ray energy in random coincide with 2 particles
      * `gE_ejectile_dc_none` - Gamma-ray energy, gated on the ejectile with random subtraction
      * `gE_ejectile_dc_ejectile` - Gamma-ray energy, gated on the ejectile, Doppler corrected for the ejectile with random subtraction
      * `gE_ejectile_dc_recoil` - Gamma-ray energy, gated on the ejectile, Doppler corrected for the recoil with random subtraction
      * `gE_recoil_dc_none` - Gamma-ray energy, gated on the recoil with random subtraction
      * `gE_recoil_dc_ejectile` - Gamma-ray energy, gated on the recoil, Doppler corrected for the ejectile with random subtraction
      * `gE_recoil_dc_recoil` - Gamma-ray energy, gated on the recoil, Doppler corrected for the recoil with random subtraction
      * `gE_2p_dc_none` - Gamma-ray energy, in coincidence with ejectile and recoil with random subtraction
      * `gE_2p_dc_ejectile` - Gamma-ray energy, in coincidence with ejectile and recoil, Doppler corrected for the ejectile with random subtraction
      * `gE_2p_dc_recoil` - Gamma-ray energy, in coincidence with ejectile and recoil, Doppler corrected for the recoil with random subtraction
      * `gE_costheta_ejectile` - Gamma-ray energy versus cos(#theta) of angle between ejectile and gamma-ray
      * `gE_costheta_recoil` - Gamma-ray energy versus cos(#theta) of angle between recoil and gamma-ray
      * `gE_vs_theta_ejectile_dc_none` - Gamma-ray energy, gated on the ejectile with random subtraction
      * `gE_vs_theta_ejectile_dc_ejectile` - Gamma-ray energy, gated on the ejectile, Doppler corrected for the ejectile with random subtraction
      * `gE_vs_theta_ejectile_dc_recoil` - Gamma-ray energy, gated on the ejectile, Doppler corrected for the recoil with random subtraction
      * `gE_vs_theta_recoil_dc_none` - Gamma-ray energy, gated on the recoil with random subtraction
      * `gE_vs_theta_recoil_dc_ejectile` - Gamma-ray energy, gated on the recoil, Doppler corrected for the ejectile with random subtraction
      * `gE_vs_theta_recoil_dc_recoil` - Gamma-ray energy, gated on the recoil, Doppler corrected for the recoil with random subtraction
      * `gE_vs_theta_2p_dc_none` - Gamma-ray energy, in coincidence with ejectile and recoil with random subtraction
      * `gE_vs_theta_2p_dc_ejectile` - Gamma-ray energy, in coincidence with ejectile and recoil, Doppler corrected for the ejectile with random subtraction
      * `gE_vs_theta_2p_dc_recoil` - Gamma-ray energy, in coincidence with ejectile and recoil, Doppler corrected for the recoil with random subtraction
      * `ggE_ejectile_dc_none` - Gamma-gamma matrix, gated on the ejectile with random subtraction
      * `ggE_ejectile_dc_ejectile` - Gamma-gamma matrix, gated on the ejectile, Doppler corrected for the ejectile with random subtraction
      * `ggE_ejectile_dc_recoil` - Gamma-gamma matrix, gated on the ejectile, Doppler corrected for the recoil with random subtraction
      * `ggE_recoil_dc_none` - Gamma-gamma matrix, gated on the recoil with random subtraction
      * `ggE_recoil_dc_ejectile` - Gamma-gamma matrix, gated on the recoil, Doppler corrected for the ejectile with random subtraction
      * `ggE_recoil_dc_recoil` - Gamma-gamma matrix, gated on the recoil, Doppler corrected for the recoil with random subtraction
   * <nop>`GammaRayAddbackParticleCoincidences`
      * `aE_prompt` - Gamma-ray energy with addback in prompt coincide with any particle
      * `aE_prompt_1p` - Gamma-ray energy with addback in prompt coincide with just 1 particle
      * `aE_prompt_2p` - Gamma-ray energy with addback in prompt coincide with 2 particles
      * `aE_random` - Gamma-ray energy with addback in random coincide with any particle
      * `aE_random_1p` - Gamma-ray energy with addback in random coincide with just 1 particle
      * `aE_random_2p` - Gamma-ray energy with addback in random coincide with 2 particles
      * `aE_ejectile_dc_none` - Gamma-ray energy with addback, gated on the ejectile with random subtraction
      * `aE_ejectile_dc_ejectile` - Gamma-ray energy with addback, gated on the ejectile, Doppler corrected for the ejectile with random subtraction
      * `aE_ejectile_dc_recoil` - Gamma-ray energy with addback, gated on the ejectile, Doppler corrected for the recoil with random subtraction
      * `aE_recoil_dc_none` - Gamma-ray energy with addback, gated on the recoil with random subtraction
      * `aE_recoil_dc_ejectile` - Gamma-ray energy with addback, gated on the recoil, Doppler corrected for the ejectile with random subtraction
      * `aE_recoil_dc_recoil` - Gamma-ray energy with addback, gated on the recoil, Doppler corrected for the recoil with random subtraction
      * `aE_2p_dc_none` - Gamma-ray energy with addback, in coincidence with ejectile and recoil with random subtraction
      * `aE_2p_dc_ejectile` - Gamma-ray energy with addback, in coincidence with ejectile and recoil, Doppler corrected for the ejectile with random subtraction
      * `aE_2p_dc_recoil` - Gamma-ray energy with addback, in coincidence with ejectile and recoil, Doppler corrected for the recoil with random subtraction
      * `aE_costheta_ejectile` - Gamma-ray energy with addback versus cos(#theta) of angle between ejectile and gamma-ray
      * `aE_costheta_recoil` - Gamma-ray energy with addback versus cos(#theta) of angle between recoil and gamma-ray
      * `aE_vs_theta_ejectile_dc_none` - Gamma-ray energy with addback, gated on the ejectile with random subtraction
      * `aE_vs_theta_ejectile_dc_ejectile` - Gamma-ray energy with addback, gated on the ejectile, Doppler corrected for the ejectile with random subtraction
      * `aE_vs_theta_ejectile_dc_recoil` - Gamma-ray energy with addback, gated on the ejectile, Doppler corrected for the recoil with random subtraction
      * `aE_vs_theta_recoil_dc_none` - Gamma-ray energy with addback, gated on the recoil with random subtraction
      * `aE_vs_theta_recoil_dc_ejectile` - Gamma-ray energy with addback, gated on the recoil, Doppler corrected for the ejectile with random subtraction
      * `aE_vs_theta_recoil_dc_recoil` - Gamma-ray energy with addback, gated on the recoil, Doppler corrected for the recoil with random subtraction
      * `aE_vs_theta_2p_dc_none` - Gamma-ray energy with addback, in coincidence with ejectile and recoil with random subtraction
      * `aE_vs_theta_2p_dc_ejectile` - Gamma-ray energy with addback, in coincidence with ejectile and recoil, Doppler corrected for the ejectile with random subtraction
      * `aE_vs_theta_2p_dc_recoil` - Gamma-ray energy with addback, in coincidence with ejectile and recoil, Doppler corrected for the recoil with random subtraction
      * `aaE_ejectile_dc_none` - Gamma-gamma matrix with addback, gated on the ejectile with random subtraction
      * `aaE_ejectile_dc_ejectile` - Gamma-gamma matrix with addback, gated on the ejectile, Doppler corrected for the ejectile with random subtraction
      * `aaE_ejectile_dc_recoil` - Gamma-gamma matrix with addback, gated on the ejectile, Doppler corrected for the recoil with random subtraction
      * `aaE_recoil_dc_none` - Gamma-gamma matrix with addback, gated on the recoil with random subtraction
      * `aaE_recoil_dc_ejectile` - Gamma-gamma matrix with addback, gated on the recoil, Doppler corrected for the ejectile with random subtraction
      * `aaE_recoil_dc_recoil` - Gamma-gamma matrix with addback, gated on the recoil, Doppler corrected for the recoil with random subtraction
   * <nop>`SegmentPhiDetermination`
      * `gE_vs_phi_dc_ejectile_seg`<i>i</i> - Gamma-ray energy versus segment phi angle, Doppler corrected for the ejectile with random subtraction for segment <i>i</i> = 0...167
      * `gE_vs_phi_dc_recoil_seg`<i>i</i> - Gamma-ray energy versus segment phi angle, Doppler corrected for the recoil with random subtraction for segment <i>i</i> = 0...167
   * <nop>`ElectronParticleCoincidences`
      *  `eE_prompt` - Electron energy in prompt coincide with any particle
      *  `eE_prompt_1p` - Electron energy in prompt coincide with just 1 particle
      *  `eE_prompt_2p` - Electron energy in prompt coincide with 2 particles
      *  `eE_random` - Electron energy in random coincide with any particle
      *  `eE_random_1p` - Electron energy in random coincide with just 1 particle
      *  `eE_random_2p` - Electron energy in random coincide with 2 particles
      *  `eE_ejectile_dc_none` - Electron energy, gated on the ejectile with random subtraction
      *  `eE_ejectile_dc_ejectile` - Electron energy, gated on the ejectile, Doppler corrected for the ejectile with random subtraction
      *  `eE_ejectile_dc_recoil` - Electron energy, gated on the ejectile, Doppler corrected for the recoil with random subtraction
      *  `eE_recoil_dc_none` - Electron energy, gated on the recoil with random subtraction
      *  `eE_recoil_dc_ejectile` - Electron energy, gated on the recoil, Doppler corrected for the ejectile with random subtraction
      *  `eE_recoil_dc_recoil` - Electron energy, gated on the recoil, Doppler corrected for the recoil with random subtraction
      *  `eE_2p_dc_none` - Electron energy, in coincidence with ejectile and recoil with random subtraction
      *  `eE_2p_dc_ejectile` - Electron energy, in coincidence with ejectile and recoil, Doppler corrected for the ejectile with random subtraction
      *  `eE_2p_dc_recoil` - Electron energy, in coincidence with ejectile and recoil, Doppler corrected for the recoil with random subtraction
      *  `eE_vs_theta_ejectile_dc_none` - Electron energy, gated on the ejectile with random subtraction
      *  `eE_vs_theta_ejectile_dc_ejectile` - Electron energy, gated on the ejectile, Doppler corrected for the ejectile with random subtraction
      *  `eE_vs_theta_ejectile_dc_recoil` - Electron energy, gated on the ejectile, Doppler corrected for the recoil with random subtraction
      *  `eE_vs_theta_recoil_dc_none` - Electron energy, gated on the recoil with random subtraction
      *  `eE_vs_theta_recoil_dc_ejectile` - Electron energy, gated on the recoil, Doppler corrected for the ejectile with random subtraction
      *  `eE_vs_theta_recoil_dc_recoil` - Electron energy, gated on the recoil, Doppler corrected for the recoil with random subtraction
      *  `eE_vs_theta_2p_dc_none` - Electron energy, in coincidence with ejectile and recoil with random subtraction
      *  `eE_vs_theta_2p_dc_ejectile` - Electron energy, in coincidence with ejectile and recoil, Doppler corrected for the ejectile with random subtraction
      *  `eE_vs_theta_2p_dc_recoil` - Electron energy, in coincidence with ejectile and recoil, Doppler corrected for the recoil with random subtraction
      *  `eE_costheta_ejectile` - Electron energy versus cos(#theta) of angle between ejectile and electron
      *  `eE_costheta_recoil` - Electron energy versus cos(#theta) of angle between recoil and electron
      *  `eE_vs_ejectile_dc_none_segment` - Electron energy, gated on the ejectile with random subtraction
      *  `eE_vs_ejectile_dc_ejectile_segment` - Electron energy, gated on the ejectile, Doppler corrected for the ejectile with random subtraction
      *  `eE_vs_ejectile_dc_recoil_segment` - Electron energy, gated on the ejectile, Doppler corrected for the recoil with random subtraction
      *  `eE_vs_recoil_dc_none_segment` - Electron energy, gated on the recoil with random subtraction
      *  `eE_vs_recoil_dc_ejectile_segment` - Electron energy, gated on the recoil, Doppler corrected for the ejectile with random subtraction
      *  `eE_vs_recoil_dc_recoil_segment` - Electron energy, gated on the recoil, Doppler corrected for the recoil with random subtraction
      *  `egE_ejectile_dc_none` - Electron-gamma matrix without addback, gated on the ejectile with random subtraction
      *  `egE_ejectile_dc_ejectile` - Electron-gamma matrix without addback, gated on the ejectile, Doppler corrected for the ejectile with random subtraction
      *  `egE_ejectile_dc_recoil` - Electron-gamma matrix without addback, gated on the ejectile, Doppler corrected for the recoil with random subtraction
      *  `egE_recoil_dc_none` - Electron-gamma matrix without addback, gated on the recoil with random subtraction
      *  `egE_recoil_dc_ejectile` - Electron-gamma matrix without addback, gated on the recoil, Doppler corrected for the ejectile with random subtraction
      *  `egE_recoil_dc_recoil` - Electron-gamma matrix without addback, gated on the recoil, Doppler corrected for the recoil with random subtraction
      *  `eaE_ejectile_dc_none` - Electron-gamma matrix with addback, gated on the ejectile with random subtraction
      *  `eaE_ejectile_dc_ejectile` - Electron-gamma matrix with addback, gated on the ejectile, Doppler corrected for the ejectile with random subtraction
      *  `eaE_ejectile_dc_recoil` - Electron-gamma matrix with addback, gated on the ejectile, Doppler corrected for the recoil with random subtraction
      *  `eaE_recoil_dc_none` - Electron-gamma matrix with addback, gated on the recoil with random subtraction
      *  `eaE_recoil_dc_ejectile` - Electron-gamma matrix with addback, gated on the recoil, Doppler corrected for the ejectile with random subtraction
      *  `eaE_recoil_dc_recoil` - Electron-gamma matrix with addback, gated on the recoil, Doppler corrected for the recoil with random subtraction
   * <nop>IonChamber
      * `ic_dE` - Ionisation chamber (gas)
      * `ic_E` - Ionisation chamber (Si)
      * `ic_dE_E` - Ionisation chamber (2-D)
   * <nop>BeamDump
      * `bdE_singles` - Beam-dump gamma-ray energy singles
      * `bd_bd_td` - Beam-dump - beam-dump time difference
      * `bdE_bdE` - Beam-dump gamma-ray coincidence matrix
      * `bdE_singles_det`<i>i</i> - Beam-dump gamma-ray energy singles in detector <i>i</i>