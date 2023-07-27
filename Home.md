Welcome to the EVS WAFS wiki!

## Basic scripts:
**Stat:**
```
dev/drivers/scripts/wafs/stats/jevs_wafs_atmos_stats.sh
jobs/wafs/stats/JEVS_WAFS_ATMOS_STATS
scripts/wafs/stats/exevs_wafs_atmos_stats.sh
```
**Plot:**
```
dev/drivers/scripts/wafs/plots/jevs_wafs_atmos_plots.sh
jobs/wafs/plots/JEVS_WAFS_ATMOS_PLOTS
scripts/wafs/plots/exevs_wafs_atmos_plots.sh
```
Formulas: 
```
ush/wafs/evs_wafs_atmos_plot_util.py
```

## To turn on WDIR plotting:
```
parm/evs_config/wafs/config.evs.stats.wafs.atmos.standalone
```
Modify VAR_NAME:
```
export VAR_NAME="TMP, WIND, WIND80, WDIR"
```

## To change the pressure levels of observation data:
**Stat:**
```
parm/evs_config/wafs/config.evs.stats.wafs.atmos.standalone
```
Modify VAR1_LEVELS_OBS:
```
export VAR1_LEVELS_OBS="P812, P696.8, P595.2, P506, P392.7"
```

**Plot:**
```
ush/wafs/evs_wafs_atmos_plot_settings.py
```
Under 'var_dict' 'ICESEV', modify obs_var_levels: <br>
```
'obs_var_levels': ['P812','P696.8','P595.2','P506','P392.7']
```