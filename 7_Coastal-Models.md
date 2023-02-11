<!-- ## :eight_spoked_asterisk: Models -->

# :floppy_disk: Menu

Segmentation Zoo allows you to apply models that have been pre-trained on labeled imagery. Those models are hosted on Zenodo.

## Orthomosaic / nadir / generic landcover classes
These models have been made for the [Seg2Map](https://github.com/Doodleverse/seg2map) package. 

Imagery must be in 8-bit jpeg format.

For orthomosaic images of coasts. For finding the water. Res-UNet model sets available for RGB imagery and the following classes:
0. other
1. water


### ortho_2class_7574784 (Coast Train)
* [Coast Train](https://coasttrain.github.io/CoastTrain/) / NAIP
* 2 class [dataset](https://coasttrain.github.io/CoastTrain/docs/Version%201:%20March%202022/data) (water, other)
* Buscombe, Daniel. (2023). Doodleverse/Segmentation Zoo/Seg2Map Res-UNet models for CoastTrain water/other segmentation of RGB 768x768 orthomosaic images (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7574784

### ortho_5class_7566992 (Coast Train)
* [Coast Train](https://coasttrain.github.io/CoastTrain/) / NAIP
* 5 class [dataset](https://coasttrain.github.io/CoastTrain/docs/Version%201:%20March%202022/data) (water, whitewater, sediment, bare terrain, other terrain)
* Buscombe, Daniel. (2023). Doodleverse/Segmentation Zoo/Seg2Map Res-UNet models for CoastTrain/5-class segmentation of RGB 768x768 NAIP images (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7566992

### orthoCT_8class_7570583 (Coast Train)
 * 8 class [dataset](https://coasttrain.github.io/CoastTrain/docs/Version%201:%20March%202022/data) (water, whitewater, sediment, bare terrain, marsh veg, terrestrial veg, ag., dev.)
* zenodo release of 8-class models for 768x768 imagery [zenodo page](https://doi.org/10.5281/zenodo.7570583)
* Buscombe, Daniel. (2023). Doodleverse/Segmentation Zoo/Seg2Map Res-UNet models for CoastTrain/8-class segmentation of RGB 768x768 NAIP images (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7570583

### chesapeake_7class_7576904 (Chesapeake)
* [Chesapeake Landcover](https://lila.science/datasets/chesapeakelandcover) (CCLC) / NAIP
* 7 class [dataset](https://lila.science/datasets/chesapeakelandcover) (water, tree canopy / forest, low vegetation / field, barren land, impervious (other), impervious (road), no data)
* set of models for 512x512 imagery [zenodo page](https://doi.org/10.5281/zenodo.7576904) 
* Buscombe, Daniel. (2023). Doodleverse/Segmentation Zoo/Seg2Map Res-UNet models for Chesapeake/7-class segmentation of RGB 512x512 high-res. images (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7576904

### NOAA_ERI_4_class_7628732 (NOAA_ERI)
* 4 class [dataset](https://doi.org/10.5281/zenodo.7628732) (water, sediment, vegetation, built envt.)
* Zenodo release of [4-class model for 512x512 imagery](https://doi.org/10.5281/zenodo.7628733)
* Goldstein, Evan B. (2023). Doodleverse/Segmentation Zoo/Seg2Map Res-UNet model for NOAA ERI/4-class segmentation of RGB 512x512 images (1.1) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7628732

### Barrier Islands
* forthcoming