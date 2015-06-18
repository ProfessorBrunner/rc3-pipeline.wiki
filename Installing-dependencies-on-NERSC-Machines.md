Some of the packages in the Astromatic suite (SExtractor, STIFF) is already installed in NERSC modules. I followed [Theodore Kisner's instructions](https://theodorekisner.com/software/hpcports/index.html) on how to load these modules: 
On Edison:

`source /project/projectdirs/cmb/modules/hpcports_NERSC.sh`

`hpcports shared_gnu`

`module load astromatic-hpcp`

So additionally, we need Montage and Montage-wrapper

``wget http://montage.ipac.caltech.edu/download/Montage_v3.3.tar.gz``

``gunzip Montage_v3.3.tar.gz``

``tar -xf Montage_v3.3.tar``