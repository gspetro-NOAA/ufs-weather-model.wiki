# Tests more than 10% slower: ursa

Candidate: RegressionTests_ursa_ufs_tracing.log; UFSWM `fb48a5f2a74aa11d9f93d754d44750ecdeacbce5`; started 20261013 21:16:47.
Baseline: wm-dev logs in wm-dev-logs_2026-10-05.
Comparison uses the **run-phase duration (second time field)**. A test is listed only if its run time increased by **strictly more than 10%** versus wm-dev.
Compiler matching follows the comparison utility: GNU to GNU; oneapi-family candidates to matching oneapi-family baselines. If a job has both intel and intelllvm baseline entries, each pair is listed separately.

Candidate TEST records: 241; baseline match pairs: 250 (237 with usable timings, 13 failed/missing-time); slow pairs: 88 across 87 distinct candidate test names; unmatched candidate records: 0. A candidate can map to both intel and intelllvm baseline variants.

| Test (candidate compiler) | wm-dev compiler | wm-dev run | Candidate run | Increase |
|---|---|---:|---:|---:|
| datm_cdeps_lm4_gswp3_oneapi | intel | 00:19 | 05:33 | **+1652.6%** |
| datm_cdeps_lm4_gswp3_rst_oneapi | intel | 00:12 | 03:19 | **+1558.3%** |
| cpld_warmstart_c12_9deg_oneapi | intel | 00:25 | 04:59 | **+1096.0%** |
| control_stochy_restart_oneapi | intel | 00:43 | 06:51 | **+855.8%** |
| rap_restart_dyn32_phy32_gnu | gnu | 01:44 | 12:15 | **+606.7%** |
| rap_restart_oneapi | intel | 01:22 | 09:07 | **+567.1%** |
| control_CubedSphereGrid_parallel_oneapi | intel | 01:43 | 11:25 | **+565.0%** |
| control_CubedSphereGrid_oneapi | intel | 01:37 | 09:55 | **+513.4%** |
| rap_control_oneapi | intel | 02:29 | 14:36 | **+487.9%** |
| hrrr_control_restart_dyn32_phy32_oneapi | intel | 01:09 | 06:41 | **+481.2%** |
| rap_decomp_oneapi | intel | 02:33 | 14:16 | **+459.5%** |
| control_lndp_oneapi | intel | 01:09 | 06:20 | **+450.7%** |
| control_p8_samf_conv32_oneapi | intel | 02:02 | 10:14 | **+403.3%** |
| control_p8_lndp_oneapi | intel | 03:28 | 17:26 | **+402.9%** |
| hrrr_control_decomp_oneapi | intel | 02:30 | 12:06 | **+384.0%** |
| rap_control_dyn64_phy32_debug_gnu | gnu | 02:05 | 10:05 | **+384.0%** |
| cpld_regional_atm_fbh_oneapi | intel | 06:18 | 29:22 | **+366.1%** |
| control_p8_rrtmgp_oneapi | intel | 02:56 | 11:16 | **+284.1%** |
| datm_cdeps_restart_cfsr_oneapi | intel | 01:18 | 04:44 | **+264.1%** |
| rap_control_gnu | gnu | 03:31 | 12:35 | **+257.8%** |
| rap_decomp_gnu | gnu | 03:27 | 11:16 | **+226.6%** |
| rap_unified_drag_suite_debug_oneapi | intel | 03:37 | 11:04 | **+206.0%** |
| rap_unified_ugwp_debug_oneapi | intel | 03:37 | 11:00 | **+204.1%** |
| datm_cdeps_control_cfsr_oneapi | intel | 02:01 | 05:52 | **+190.9%** |
| hrrr_control_debug_dyn32_phy32_oneapi | intel | 03:23 | 09:44 | **+187.7%** |
| control_c48_oneapi | intel | 04:31 | 10:10 | **+125.1%** |
| control_c48_gnu | gnu | 06:02 | 13:10 | **+118.2%** |
| datm_cdeps_control_cfsr_gnu | gnu | 02:14 | 04:30 | **+101.5%** |
| control_csawmg_debug_gnu | gnu | 01:46 | 03:09 | **+78.3%** |
| datm_cdeps_lnd_gswp3_oneapi | intel | 00:44 | 01:12 | **+63.6%** |
| datm_cdeps_lnd_era5_oneapi | intel | 00:32 | 00:49 | **+53.1%** |
| conus13km_2threads_oneapi | intel | 00:50 | 01:13 | **+46.0%** |
| hrrr_control_2threads_dyn32_phy32_oneapi | intel | 01:46 | 02:32 | **+43.4%** |
| control_wam_oneapi | intel | 02:18 | 03:17 | **+42.8%** |
| datm_cdeps_lnd_era5_rst_oneapi | intel | 00:22 | 00:31 | **+40.9%** |
| conus13km_2threads_gnu | gnu | 01:10 | 01:36 | **+37.1%** |
| hrrr_control_oneapi | intel | 02:24 | 03:12 | **+33.3%** |
| control_c48_lnd_iau_oneapi | intel | 04:25 | 05:50 | **+32.1%** |
| conus13km_restart_oneapi | intel | 01:09 | 01:31 | **+31.9%** |
| control_restart_p8_atmlnd_oneapi | intel | 01:24 | 01:49 | **+29.8%** |
| control_p8_atmlnd_oneapi | intel | 02:23 | 03:02 | **+27.3%** |
| conus13km_decomp_oneapi | intel | 01:56 | 02:24 | **+24.1%** |
| hrrr_control_restart_oneapi | intel | 01:19 | 01:38 | **+24.1%** |
| conus13km_control_oneapi | intel | 01:56 | 02:21 | **+21.6%** |
| regional_2threads_oneapi | intel | 02:07 | 02:33 | **+20.5%** |
| rap_sfcdiff_decomp_oneapi | intel | 02:33 | 03:03 | **+19.6%** |
| hafs_regional_atm_thompson_gfdlsf_oneapi | intel | 02:29 | 02:57 | **+18.8%** |
| rap_sfcdiff_oneapi | intel | 02:29 | 02:56 | **+18.1%** |
| cpld_restart_sfs_oneapi | intel | 04:27 | 05:15 | **+18.0%** |
| control_c192_oneapi | intel | 04:57 | 05:50 | **+17.8%** |
| regional_noquilt_oneapi | intel | 03:30 | 04:07 | **+17.6%** |
| control_c48.v2.sfc_oneapi | intel | 04:03 | 04:45 | **+17.3%** |
| hrrr_control_2threads_oneapi | intel | 02:03 | 02:24 | **+17.1%** |
| conus13km_restart_gnu | gnu | 01:43 | 02:00 | **+16.5%** |
| hafs_global_1nest_atm_oneapi | intel | 01:40 | 01:56 | **+16.0%** |
| hafs_global_multiple_4nests_atm_oneapi | intel | 06:07 | 07:05 | **+15.8%** |
| control_restart_p8_oneapi | intel | 01:16 | 01:28 | **+15.8%** |
| rap_control_dyn64_phy32_oneapi | intel | 02:43 | 03:08 | **+15.3%** |
| control_wam_debug_gnu | gnu | 04:34 | 05:16 | **+15.3%** |
| rap_sfcdiff_restart_oneapi | intel | 01:22 | 01:34 | **+14.6%** |
| regional_netcdf_parallel_oneapi | intel | 03:33 | 04:04 | **+14.6%** |
| hafs_regional_telescopic_2nests_atm_oneapi | intel | 04:09 | 04:45 | **+14.5%** |
| cpld_control_c48_5deg_oneapi | intel | 04:17 | 04:54 | **+14.4%** |
| regional_control_oneapi | intel | 03:32 | 04:02 | **+14.2%** |
| rap_restart_dyn32_phy32_oneapi | intel | 01:11 | 01:21 | **+14.1%** |
| regional_2dwrtdecomp_oneapi | intel | 03:33 | 04:03 | **+14.1%** |
| control_p8_mynn_oneapi | intel | 02:09 | 02:27 | **+14.0%** |
| control_latlon_oneapi | intel | 01:41 | 01:55 | **+13.9%** |
| hafs_regional_1nest_atm_oneapi | intel | 03:30 | 03:59 | **+13.8%** |
| control_p8_ugwpv1_oneapi | intel | 02:05 | 02:22 | **+13.6%** |
| cpld_control_sfs_oneapi | intelllvm | 08:35 | 09:43 | **+13.2%** |
| cpld_control_sfs_oneapi | intel | 08:37 | 09:43 | **+12.8%** |
| merra2_thompson_oneapi | intel | 02:30 | 02:49 | **+12.7%** |
| control_wrtGauss_netcdf_parallel_oneapi | intel | 01:43 | 01:56 | **+12.6%** |
| rap_control_dyn32_phy32_oneapi | intel | 02:10 | 02:26 | **+12.3%** |
| regional_decomp_oneapi | intel | 03:41 | 04:08 | **+12.2%** |
| conus13km_debug_2threads_gnu | gnu | 04:08 | 04:38 | **+12.1%** |
| control_p8_oneapi | intel | 02:05 | 02:20 | **+12.0%** |
| control_decomp_p8_oneapi | intel | 02:08 | 02:23 | **+11.7%** |
| rrfs_v1beta_oneapi | intel | 04:26 | 04:57 | **+11.7%** |
| control_c384_oneapi | intel | 05:53 | 06:34 | **+11.6%** |
| control_wam_debug_oneapi | intel | 09:22 | 10:25 | **+11.2%** |
| hafs_regional_specified_moving_1nest_atm_oneapi | intel | 02:24 | 02:40 | **+11.1%** |
| hafs_global_storm_following_1nest_atm_oneapi | intel | 00:46 | 00:51 | **+10.9%** |
| regional_restart_oneapi | intel | 02:00 | 02:13 | **+10.8%** |
| gnv1_nested_oneapi | intel | 02:24 | 02:39 | **+10.4%** |
| rap_progcld_thompson_debug_oneapi | intel | 03:43 | 04:06 | **+10.3%** |
| hrrr_control_dyn32_phy32_oneapi | intel | 02:07 | 02:20 | **+10.2%** |

## Baseline provenance

- RegressionTests_ursa.log: UFSWM `9f090d847e5fecc34250f26ea445756017b93f64`, started 20260930 05:09:03.

## Notes

- This report compares observed runs, not controlled repeated benchmarks; source revisions and run dates differ.
- Percent changes use wm-dev run time as denominator. Short baseline runs can yield large percentages.
