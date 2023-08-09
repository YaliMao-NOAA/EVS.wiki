## Website URL
```
https://www.emc.ncep.noaa.gov/users/verification/aviation/wafs/para/
```

## Job card to transfer plotting tarballs to RZDM and untar the images
```
/lfs/h2/emc/vpppg/noscrub/yali.mao/git/save/evs/transfer_rzdm_evs_wafs_atmos_plots.sh
```
**How to run?**
```
export RUN=para ; export PDY=20230804 ; qsub < /lfs/h2/emc/vpppg/noscrub/yali.mao/git/save/evs/transfer_rzdm_evs_wafs_atmos_plots.sh
```
**It remotely runs the script on RZDM to untar the images then delete the tarballs.**
```
/home/people/emc/www/htdocs/users/verification/aviation/wafs/scripts/untar_images_atmos.sh
```

