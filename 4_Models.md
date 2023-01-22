
<!-- ## :eight_spoked_asterisk: Models -->

# :floppy_disk: Menu

Segmentation Zoo allows you to apply models that have been pre-trained on labeled imagery. Those models are hosted on Zenodo.

## Landsat/Sentinel-2 models
Imagery must be in 8-bit jpeg format. All models are Residual UNets 


### 2-class 

#### sat_RGB_2class_7448405
Zenodo release: https://zenodo.org/record/7448405

For Landsat-7/8, Sentinel-2, and similar satellite scenes. Res-UNet model sets available for 3-band visible-band (RGB) imagery

and the following classes:
1. water (unbroken wate, surf)
2. other (sediment, development, bare terrain, vegetated terrain, etc)

#### sat_5band_2class_7448390
Zenodo release: https://zenodo.org/record/7448390

For Landsat-7/8, Sentinel-2, and similar satellite scenes. Res-UNet model sets available for 5-band (R+G+B+NIR+SWIR) imagery

and the following classes:
1. water (unbroken wate, surf)
2. other (sediment, development, bare terrain, vegetated terrain, etc)

#### sat_NDWI_2class_7557072
Zenodo release: https://zenodo.org/record/7557072

For Landsat-7/8, Sentinel-2, and similar satellite scenes. Res-UNet model sets available for 1-band NDWI imagery

and the following classes:
1. water (unbroken wate, surf)
2. other (sediment, development, bare terrain, vegetated terrain, etc)

#### sat_MNDWI_2class_7557080
Zenodo release: https://zenodo.org/record/7557080

For Landsat-7/8, Sentinel-2, and similar satellite scenes. Res-UNet model sets available for 1-band MNDWI imagery

and the following classes:
1. water (unbroken wate, surf)
2. other (sediment, development, bare terrain, vegetated terrain, etc)


### 4-class 

#### sat_RGB_4class_6950472
Zenodo release: https://zenodo.org/record/6950472

For Landsat-7/8, Sentinel-2, and similar satellite scenes. Res-UNet model sets available for 3-band visible-band (RGB) imagery

and the following classes:
1. water (unbroken water)
2. whitewater (surf, active wave breaking)
3. sediment (natural deposits of sand. gravel, mud, etc)
4. other (development, bare terrain, vegetated terrain, etc)


#### sat_5band_4class_7344606
Zenodo release: https://zenodo.org/record/7344606

For Landsat-7/8, Sentinel-2, and similar satellite scenes. Res-UNet model sets available for 5-band (R+G+B+NIR+SWIR) imagery

and the following classes:
1. water (unbroken water)
2. whitewater (surf, active wave breaking)
3. sediment (natural deposits of sand. gravel, mud, etc)
4. other (development, bare terrain, vegetated terrain, etc)

#### sat_NDWI_4class_7352859
Zenodo release: https://zenodo.org/record/7352859

For Landsat-7/8, Sentinel-2, and similar satellite scenes. Res-UNet model sets available for 1-band NDWI imagery

and the following classes:
1. water (unbroken water)
2. whitewater (surf, active wave breaking)
3. sediment (natural deposits of sand. gravel, mud, etc)
4. other (development, bare terrain, vegetated terrain, etc)

#### sat_MNDWI_4class_7352850
Zenodo release: https://zenodo.org/record/7352850

For Landsat-7/8, Sentinel-2, and similar satellite scenes. Res-UNet model sets available for 1-band MNDWI imagery

and the following classes:
1. water (unbroken water)
2. whitewater (surf, active wave breaking)
3. sediment (natural deposits of sand. gravel, mud, etc)
4. other (development, bare terrain, vegetated terrain, etc)


#### sat_7band_4class_7358284
Zenodo release: https://zenodo.org/record/7358284

For Landsat-7/8, Sentinel-2, and similar satellite scenes. Res-UNet model sets available for 7-band (R+G+B+NIR+SWIR+NDWI+MNDWI) imagery

and the following classes:
1. water (unbroken water)
2. whitewater (surf, active wave breaking)
3. sediment (natural deposits of sand. gravel, mud, etc)
4. other (development, bare terrain, vegetated terrain, etc)


### Aerial shoreline image models
Imagery must be in 8-bit jpeg format. `aerial_2class_6234122` contains Residual UNets whereas `aerial_2class_6235090` contains UNets 

#### aerial_2class_6234122
Zenodo release: https://zenodo.org/record/6234122

For oblique aerial images of coasts. For finding the water. Res-UNet model sets available for RGB imagery and the following classes:
0. water
1. land

#### aerial_2class_6235090
Zenodo release: https://zenodo.org/record/6235090

For oblique aerial images of coasts. For finding the water. UNet model sets available for for RGB imagery and the following classes:
0. water
1. land


### Orthomosaic shoreline image models

Imagery must be in 8-bit jpeg format. `ortho_2class_6410157` contains Residual UNets 

#### ortho_2class_6410157
Zenodo release: https://zenodo.org/record/6410157

For orthomosaic images of coasts. For finding the water. Res-UNet model sets available for RGB imagery and the following classes:
0. other
1. water