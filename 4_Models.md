
<!-- ## :eight_spoked_asterisk: Models -->

## :floppy_disk: Menu

Segmentation Zoo allows you to apply models that have been pre-trained on labeled imagery. Those models are hosted on Zenodo.

### Landsat models
Imagery must be in 8-bit jpeg format. These are the models that made the forthcoming paper: Buscombe and Goldstein (in prep.) "A Reproducible and Reusable Pipeline for Segmentation of Geoscientific Imagery." intended for Earth and Space Science. The models were trained on a subset of the "Coast Train" dataset, described in the forthcoming manuscript Buscombe et al (in prep) "A 1.2 Billion Pixel Human-Labeled Dataset for Data-Driven Classification of Coastal Environments" intended for Scientific Data.

`landsat_6229071` contains Residual UNets whereas `landsat_6230083` contains UNets 

#### landsat_6229071
Zenodo release: https://zenodo.org/record/6229071#.YhVhafuIZhE

For Landsat-8 and similar satellite scenes. Res-UNet model sets available for the following imagery types:
1. 3-band: optical (RGB)
2. 5-band: combined optical (RGB) near-infrared (NIR) and short-wave-infrared (SWIR)
3. 1-band: modified normalized water index (MNDWI)
4. 1-band: normalized water index (NDWI)

and the following classes:
0. null
1. water (unbroken water)
2. whitewater (surf, active wave breaking)
3. sediment (natural deposits of sand. gravel, mud, etc)
4. other (development, bare terrain, vegetated terrain, etc)


#### landsat_6230083
Zenodo release: https://zenodo.org/record/6230083#.YhVptvuIZhE

For Landsat-8 and similar satellite scenes. UNet model sets available for the following imagery types:
1. 3-band: optical (RGB)
2. 5-band: combined optical (RGB) near-infrared (NIR) and short-wave-infrared (SWIR)
3. 1-band: modified normalized water index (MNDWI)
4. 1-band: normalized water index (NDWI)

and the following classes:
0. null
1. water (unbroken water)
2. whitewater (surf, active wave breaking)
3. sediment (natural deposits of sand. gravel, mud, etc)
4. other (development, bare terrain, vegetated terrain, etc)


### Sand/coin image models
Imagery must be in 8-bit jpeg format. 

#### coin_6229579
Zenodo release: https://zenodo.org/record/6229579#.YhWk0_uIZhE

For images of sand with a coin for scale. For finding the coin. Res-UNet model sets available for the following imagery types:
1. 3-band: optical (RGB)

and the following classes:
0. other
1. coin


### Aerial shoreline image models
Imagery must be in 8-bit jpeg format. `aerial_6234122` contains Residual UNets whereas `aerial_6235090` contains UNets 

#### aerial_6234122
Zenodo release: https://zenodo.org/record/6234122#.YhWiPfuIZhE

For oblique aerial images of coasts. For finding the water. Res-UNet model sets available for the following imagery types:
1. 3-band: optical (RGB)

and the following classes:
0. water
1. land

#### aerial_6235090
Zenodo release: https://zenodo.org/record/6235090#.YhWjH_uIZhE

For oblique aerial images of coasts. For finding the water. UNet model sets available for the following imagery types:
1. 3-band: optical (RGB)

and the following classes:
0. water
1. land


### Orthomosaic shoreline image models

Imagery must be in 8-bit jpeg format. `ortho_6410157` contains Residual UNets 

#### ortho_6410157
Zenodo release: https://zenodo.org/record/6410157#.Ykn8xTxlDJk

For orthomosaic images of coasts. For finding the water. Res-UNet model sets available for the following imagery types:
1. 3-band: optical (RGB)

and the following classes:
0. other
1. water