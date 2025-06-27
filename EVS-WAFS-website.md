## Website URL
```
https://www.emc.ncep.noaa.gov/users/verification/aviation/wafs/prod/
```

## Job card to transfer plotting tarballs to RZDM and untar the images
```
/lfs/h2/emc/vpppg/noscrub/yali.mao/git/save/evs/plot_transfer2rzdm.sh
```
**How to run?**
```
export COMOUT=where_plot_tarball_is ; qsub < /lfs/h2/emc/vpppg/noscrub/yali.mao/git/save/evs/plot_transfer2rzdm.sh
```
**It remotely runs the script on RZDM to untar the images then delete the tarballs.**
```
/home/people/emc/www/htdocs/users/verification/aviation/wafs/scripts/untar_images_atmos.sh
```

