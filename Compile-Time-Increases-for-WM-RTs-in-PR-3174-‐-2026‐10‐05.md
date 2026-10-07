# 3174 compile jobs slower than wm-dev

Slower compile jobs only, ranked by percentage increase in full compile-job duration (the first logged time). oneapi matches intel/intelllvm; GNU matches GNU. Where both Intel variants exist, the name identifies the baseline compiler. Failed, missing and ambiguous comparisons are excluded; a zero baseline is N/A.

| Test/job name (compiler) | Machine | Compile-time increase |
|---|---|---:|
| rrfs_dyn64_phy32_oneapi (vs wm-dev intelllvm) | ursa | +112.6% |
| rrfs_dyn32_phy32_oneapi | orion | +106.8% |
| rrfs_dyn32_phy32_oneapi (vs wm-dev intelllvm) | ursa | +97.3% |
| rrfs_oneapi | ursa | +97.3% |
| rrfs_dyn32_phy32_faster_cdeps_oneapi | orion | +91.2% |
| atm_dyn32_rad32_oneapi | ursa | +83.8% |
| rrfs_dyn32_phy32_faster_cdeps_oneapi | ursa | +83.8% |
| rrfs_dyn64_phy32_oneapi (vs wm-dev intel) | ursa | +83.5% |
| atm_dyn32_oneapi | ursa | +83.1% |
| rrfs_oneapi | hercules | +77.0% |
| atm_dyn32_rad32_oneapi | gaeac6 | +70.1% |
| atm_fbh_oneapi | gaeac6 | +70.0% |
| atml_oneapi | gaeac6 | +70.0% |
| atm_dyn32_conv32_oneapi | ursa | +69.8% |
| rrfs_dyn32_phy32_oneapi (vs wm-dev intel) | ursa | +69.8% |
| rrfs_dyn64_phy32_oneapi | gaeac6 | +69.8% |
| atm_fbh_oneapi | ursa | +69.6% |
| atml_oneapi | ursa | +69.6% |
| rrfs_dyn32_phy32_faster_cdeps_oneapi | gaeac6 | +69.6% |
| rrfs_dyn32_phy32_oneapi | gaeac6 | +69.6% |
| rrfs_oneapi | gaeac6 | +69.2% |
| atm_dyn32_oneapi | hercules | +69.2% |
| hafsw_oneapi | orion | +68.0% |
| atm_fbh_oneapi | hercules | +66.0% |
| rrfs_oneapi | orion | +66.0% |
| rrfs_dyn32_phy32_oneapi | hercules | +65.9% |
| atm_dyn32_oneapi | orion | +65.9% |
| rrfs_dyn32_phy32_faster_cdeps_oneapi | hercules | +65.7% |
| rrfs_dyn64_phy32_oneapi | hercules | +65.7% |
| atm_dyn32_conv32_oneapi | hercules | +65.5% |
| atml_oneapi | orion | +61.8% |
| rrfs_dyn64_phy32_oneapi | orion | +61.0% |
| atml_oneapi | hercules | +59.2% |
| atm_fbh_oneapi | orion | +49.4% |
| atm_dyn32_conv32_oneapi | gaeac6 | +49.3% |
| atm_dyn32_rad32_oneapi | hercules | +49.3% |
| atm_dyn32_oneapi | gaeac6 | +49.1% |
| atm_dyn32_conv32_oneapi | orion | +48.8% |
| hafsw_oneapi | hercules | +45.0% |
| atm_dyn32_rad32_oneapi | orion | +39.1% |
| hafsw_oneapi | gaeac6 | +32.8% |
| atm_dyn32_phy32_debug_gnu | ursa | +31.4% |
| atml_debug_oneapi | hercules | +24.3% |
| datm_cdeps_gnu | ursa | +24.3% |
| hafsw_oneapi | ursa | +19.6% |
| s2s_32bit_sfs_gnu | ursa | +8.2% |
| s2sw_32bit_pdlib_gnu | ursa | +8.2% |
| s2sw_32bit_pdlib_debug_gnu | hercules | +1.1% |
| atm_dyn32_debug_gnu | hercules | +0.8% |
| atm_dyn64_phy32_debug_gnu | hercules | +0.8% |
| datm_cdeps_land_oneapi | hercules | +0.8% |
| s2s_32bit_sfs_debug_gnu | hercules | +0.5% |
| wam_debug_gnu | hercules | +0.5% |
| atm_debug_dyn32_oneapi | ursa | +0.5% |
| wam_debug_oneapi | ursa | +0.5% |
| atm_dyn32_phy32_debug_gnu | hercules | +0.4% |
| atm_gnu | hercules | +0.4% |
| atm_mpas_dyn32_debug_gnu | hercules | +0.4% |
| rrfs_dyn32_phy32_gnu | hercules | +0.4% |
| s2sw_32bit_pdlib_debug_oneapi (vs wm-dev intelllvm) | ursa | +0.4% |
| atm_dyn64_phy32_gnu | hercules | +0.3% |
| catchem_oneapi | hercules | +0.3% |
