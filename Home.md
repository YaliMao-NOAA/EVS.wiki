Welcome to the EVS WAFS wiki!

1. To turn on WDIR plotting:
parm/evs_config/wafs/config.evs.stats.wafs.atmos.standalone
export VAR_NAME="TMP, WIND, WIND80 WDIR"

2. To change the pressure levels of observation data:
Stat:
parm/evs_config/wafs/config.evs.stats.wafs.atmos.standalone
export VAR1_LEVELS_OBS="P812, P696.8, P595.2, P506, P392.7"

Plot:
ush/wafs/evs_wafs_atmos_plot_settings.py
Under 'var_dict' 'ICESEV':
'obs_var_levels': ['P812','P696.8','P595.2','P506','P392.7']