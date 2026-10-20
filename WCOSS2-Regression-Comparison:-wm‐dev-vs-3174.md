# WCOSS2 Regression Comparison: wm-dev vs 3174

## Inputs

| Branch | Log | Starting time | UFSWM hash | Compiler |
|---|---|---|---|---|
| wm-dev | `RegressionTests_wcoss2.log` | 2026-10-08 12:14:17 | `0b6f5db2330185bf9a6843b21bc677f1f4c55d77` | Intel |
| 3174 | `3174_RegressionTests_wcoss2.log` | 2026-10-16 15:11:19 | `c38aade9b6088398ce4111a1c42023f50daad2bf` | oneAPI |

The comparison is restricted to these two WCOSS2 logs. Intel and oneAPI are treated as members of the same compiler family, following the existing comparison rules. The tested UFSWM revisions also differ.

## Summary

| Job type | Metric | Comparable | Faster on 3174 | Slower on 3174 | Unchanged | Median change |
|---|---|---:|---:|---:|---:|---:|
| Compile | Full compile-job duration (first time field) | 31/32 | 13 | 15 | 3 | 0.0% |
| Test | Run-phase duration (second time field) | 151/152 | 38 | 102 | 11 | +0.6% |

Percentage change is `(3174 - wm-dev) / wm-dev`. Positive values are slower on 3174. The median is calculated across comparable jobs and rounded to one decimal place.

One wm-dev compile, `catchem_intel`, and its test, `catchem_control_intel`, have no matching 3174 records and are excluded. All other candidate records have a matched wm-dev record.

## Compile Jobs

### Largest increases

| Compile job | wm-dev | 3174 | Change |
|---|---:|---:|---:|
| `s2sw_32bit_pdlib` | 20:18 | 24:18 | +19.7% |
| `atm_ds2s_docn_pcice` | 19:12 | 22:22 | +16.5% |
| `s2s_32bit_sfs` | 19:13 | 22:15 | +15.8% |
| `s2s_aoflux` | 20:14 | 22:17 | +10.1% |
| `s2sw_pdlib` | 20:12 | 22:14 | +10.1% |
| `s2swl` | 20:15 | 22:16 | +10.0% |
| `s2sw` | 20:18 | 22:17 | +9.8% |
| `s2swa_32bit` | 21:18 | 22:14 | +4.4% |
| `hafs_all` | 13:04 | 13:12 | +1.0% |
| `hafsw` | 13:04 | 13:12 | +1.0% |

### Largest decreases

| Compile job | wm-dev | 3174 | Change |
|---|---:|---:|---:|
| `atmaero` | 19:27 | 13:03 | -32.9% |
| `hafs_mom6w` | 14:09 | 13:13 | -6.6% |
| `rrfs_dyn64_phy32` | 12:07 | 12:03 | -0.6% |
| `rrfs_dyn32_phy32` | 12:06 | 12:03 | -0.4% |
| `rrfs_dyn32_phy32_faster_cdeps` | 12:06 | 12:03 | -0.4% |
| `atm_dyn32` | 13:08 | 13:05 | -0.4% |
| `atmaq` | 12:04 | 12:02 | -0.3% |
| `atm_dyn32_rad32` | 13:05 | 13:03 | -0.3% |
| `atm_dyn32_conv32` | 13:06 | 13:04 | -0.3% |
| `atmaq_debug` | 07:59 | 07:58 | -0.2% |

## Test Runtimes

### Largest increases

| Test | wm-dev run time | 3174 run time | Change |
|---|---:|---:|---:|
| `cpld_restart_c12_9deg` | 00:41 | 00:45 | +9.8% |
| `hafs_global_storm_following_1nest_atm` | 01:20 | 01:27 | +8.8% |
| `hrrr_control_dyn32_phy32` | 03:07 | 03:21 | +7.5% |
| `cpld_restart_c24_9deg` | 00:45 | 00:48 | +6.7% |
| `control_stochy` | 01:57 | 02:04 | +6.0% |
| `hafs_global_1nest_atm` | 02:52 | 03:01 | +5.2% |
| `cpld_restart_c48_5deg` | 01:23 | 01:27 | +4.8% |
| `conus13km_gl_inline` | 02:09 | 02:15 | +4.7% |
| `hafs_regional_atm_thompson_gfdlsf` | 03:42 | 03:51 | +4.1% |
| `hafs_regional_specified_moving_1nest_atm` | 04:01 | 04:10 | +3.7% |

### Largest decreases

| Test | wm-dev run time | 3174 run time | Change |
|---|---:|---:|---:|
| `cpld_warmstart_c24_5deg` | 00:56 | 00:51 | -8.9% |
| `cpld_control_c12_9deg` | 00:59 | 00:55 | -6.8% |
| `cpld_warmstart_c12_9deg` | 00:50 | 00:47 | -6.0% |
| `cpld_control_c24_9deg` | 01:19 | 01:16 | -3.8% |
| `cpld_warmstart_c24_9deg` | 00:56 | 00:54 | -3.6% |
| `control_restart_p8` | 02:04 | 02:00 | -3.2% |
| `rap_restart_dyn32_phy32` | 01:55 | 01:52 | -2.6% |
| `control_debug_p8` | 03:16 | 03:11 | -2.6% |
| `hrrr_control_decomp_dyn32_phy32` | 03:23 | 03:18 | -2.5% |
| `cpld_debug_gfsv17` | 20:23 | 19:53 | -2.5% |
