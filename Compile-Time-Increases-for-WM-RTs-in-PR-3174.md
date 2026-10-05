# 3174 compile jobs slower than wm-dev

Slower compile jobs only, ranked by percentage increase in full compile-job duration (the first logged time). oneapi matches intel/intelllvm; GNU matches GNU. Where both Intel variants exist, the name identifies the baseline compiler. Failed, missing and ambiguous comparisons are excluded; a zero baseline is N/A.

| Test/job name (compiler) | Machine | Compile-time increase |
|---|---|---:|
| datm_cdeps_land_oneapi | hercules | +139.2% |
| atm_debug_dyn32_gnu | hercules | +126.3% |
| wam_debug_gnu | hercules | +126.3% |
| atml_oneapi | ursa | +125.5% |
| atm_gnu | hercules | +120.4% |
| atm_fbh_oneapi | ursa | +97.2% |
| rrfs_dyn32_phy32_oneapi (vs wm-dev intelllvm) | ursa | +97.0% |
| rrfs_oneapi | ursa | +97.0% |
| rrfs_dyn64_phy32_oneapi (vs wm-dev intelllvm) | ursa | +96.5% |
| rrfs_dyn32_phy32_gnu | hercules | +96.0% |
| rrfs_gnu | hercules | +95.6% |
| rrfs_dyn32_phy32_oneapi | orion | +90.3% |
| rrfs_dyn32_phy32_faster_cdeps_oneapi | ursa | +83.5% |
| atml_oneapi | hercules | +78.6% |
| atm_fbh_oneapi | orion | +77.6% |
| atm_dyn64_phy32_gnu | hercules | +77.4% |
| rrfs_dyn32_phy32_faster_cdeps_oneapi | orion | +75.9% |
| rrfs_dyn32_phy32_faster_cdeps_oneapi | gaeac6 | +70.3% |
| rrfs_dyn64_phy32_oneapi | gaeac6 | +70.3% |
| atm_fbh_oneapi | gaeac6 | +70.0% |
| atml_oneapi | gaeac6 | +70.0% |
| atm_dyn32_rad32_oneapi | gaeac6 | +69.6% |
| atm_dyn32_rad32_oneapi | ursa | +69.6% |
| rrfs_dyn32_phy32_oneapi (vs wm-dev intel) | ursa | +69.6% |
| rrfs_dyn64_phy32_oneapi (vs wm-dev intel) | ursa | +69.6% |
| atm_dyn32_oneapi | ursa | +69.2% |
| rrfs_oneapi | gaeac6 | +69.2% |
| rrfs_dyn64_phy32_oneapi | orion | +68.5% |
| hafsw_oneapi | orion | +68.0% |
| rrfs_oneapi | orion | +66.0% |
| atm_fbh_oneapi | hercules | +65.5% |
| atm_dyn32_rad32_oneapi | orion | +65.4% |
| rrfs_oneapi | hercules | +65.3% |
| rrfs_dyn32_phy32_oneapi | gaeac6 | +56.4% |
| rrfs_dyn32_phy32_faster_cdeps_oneapi | hercules | +54.4% |
| rrfs_dyn32_phy32_oneapi | hercules | +54.4% |
| rrfs_dyn64_phy32_oneapi | hercules | +54.4% |
| atm_dyn32_oneapi | hercules | +49.3% |
| atm_dyn32_rad32_oneapi | hercules | +49.1% |
| atm_dyn32_oneapi | gaeac6 | +49.1% |
| atm_mpas_dyn32_gnu | hercules | +47.8% |
| csawmg_gnu | hercules | +47.8% |
| atmaq_debug_oneapi | hercules | +47.4% |
| atml_debug_oneapi | hercules | +47.4% |
| hafsw_oneapi | hercules | +44.7% |
| hafsw_oneapi | gaeac6 | +43.9% |
| atml_oneapi | orion | +37.2% |
| s2s_32bit_sfs_debug_gnu | hercules | +32.1% |
| atm_dyn32_phy32_debug_gnu | ursa | +31.4% |
| atm_mpas_dyn32_debug_gnu | ursa | +31.4% |
| rrfs_dyn32_phy32_debug_oneapi | hercules | +30.9% |
| hafsw_oneapi | ursa | +29.5% |
| atm_dyn32_debug_gnu | hercules | +24.8% |
| atm_dyn32_phy32_debug_gnu | hercules | +24.4% |
| atm_dyn64_phy32_debug_gnu | hercules | +24.4% |
| s2s_32bit_sfs_gnu | hercules | +16.6% |
| catchem_oneapi | hercules | +16.5% |
| datm_cdeps_gnu | ursa | +16.1% |
| atmaq_oneapi | hercules | +10.7% |
| s2s_32bit_sfs_gnu | ursa | +8.2% |
| s2sw_32bit_pdlib_gnu | ursa | +8.2% |
| datm_cdeps_gnu | hercules | +5.6% |
| datm_cdeps_land_oneapi | gaeac6 | +0.8% |
| s2sw_32bit_pdlib_debug_gnu | hercules | +0.5% |
| atm_mpas_dyn32_debug_gnu | hercules | +0.4% |
| datm_cdeps_debug_oneapi | hercules | +0.3% |
| atml_debug_oneapi | orion | +0.3% |
