<!-- ## :eight_spoked_asterisk: Models -->

# :floppy_disk: Menu

Segmentation Zoo allows you to apply models that have been pre-trained on labeled imagery. Those models are hosted on Zenodo.

## Orthomosaic / generic landcover classes
These models have been made for the [Seg2Map](https://github.com/Doodleverse/seg2map) package. 

### ortho_5class_7566992
* [Coast Train](https://coasttrain.github.io/CoastTrain/) / NAIP
* 5 class [dataset](https://coasttrain.github.io/CoastTrain/docs/Version%201:%20March%202022/data) (water, whitewater, sediment, bare terrain, other terrain)
* Buscombe, Daniel. (2023). Doodleverse/Segmentation Zoo/Seg2Map Res-UNet models for CoastTrain/5-class segmentation of RGB 768x768 NAIP images (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7566992

### Coast Train 3 (forthcoming)
 * 8 class [dataset](https://coasttrain.github.io/CoastTrain/docs/Version%201:%20March%202022/data) (water, whitewater, sediment, bare terrain, marsh veg, terrestrial veg, ag., dev.)
* zenodo release of 8-class models for 768x768 imagery [zenodo page](https://doi.org/10.5281/zenodo.7570583)   

### floodnet_10class_7566810
* [FloodNet](https://github.com/BinaLab/FloodNet-Challenge-EARTHVISION2021) / UAV
* 10 class [dataset](https://github.com/BinaLab/FloodNet-Challenge-EARTHVISION2021) (Background, Building-flooded, Building-non-flooded, Road-flooded, Road-non-flooded, Water, Tree, Vehicle, Pool, Grass)
* zenodo release for 768 x 512 models [zenodo page](https://doi.org/10.5281/zenodo.7566810)
* Buscombe, Daniel. (2023). Doodleverse/Segmentation Zoo/Seg2Map Res-UNet models for FloodNet/10-class segmentation of RGB 768x512 UAV images (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7566810

### FloodNet1024 (forthcoming)
* [FloodNet](https://github.com/BinaLab/FloodNet-Challenge-EARTHVISION2021) / UAV
* 10 class [dataset](https://github.com/BinaLab/FloodNet-Challenge-EARTHVISION2021) (Background, Building-flooded, Building-non-flooded, Road-flooded, Road-non-flooded, Water, Tree, Vehicle, Pool, Grass)
* zenodo release for 1024 x 768 models [zenodo page](https://doi.org/10.5281/zenodo.7566797)

### Chesapeake (forthcoming)
* [Chesapeake Landcover](https://lila.science/datasets/chesapeakelandcover) (CCLC) / NAIP
* 7 class [dataset](https://lila.science/datasets/chesapeakelandcover) (water, tree canopy / forest, low vegetation / field, barren land, impervious (other), impervious (road), no data)
* set of models for 512x512 imagery [zenodo page](https://doi.org/10.5281/zenodo.7576904) 

### EnviroAtlas (forthcoming)
* [EnviroAtlas](https://zenodo.org/record/6268150#.Y9H3vxzMLRZ) / NAIP 
* 6 class dataset (water, impervious, barren, trees, herbaceous, shrubland)
* zenodo release for 1024 x 1024 models [zenodo page](https://doi.org/10.5281/zenodo.7576909)

### OpenEarthMap (forthcoming)
* [OpenEarthMap](https://open-earth-map.org/) / aerial / high-res. sat
* 9 class [dataset](https://zenodo.org/record/7223446#.Y9IN2BzMLRY) (bareland, rangeland, dev., road, tree, water, ag., building, nodata)
* zenodo release for 512x512 imagery [zenodo page](https://doi.org/10.5281/zenodo.7576894) 

### DeepGlobe (forthcoming)
* [DeepGlobe](https://arxiv.org/abs/1805.06561) / aerial / high-res. sat
* 7 class [dataset](https://www.kaggle.com/datasets/balraj98/deepglobe-land-cover-classification-dataset) (urban, ag., rangeland, forest, water, bare, unknown)
* zenodo release for 512x512 imagery [zenodo page](https://doi.org/10.5281/zenodo.7576898) 


## Orthomosaic / coastal water

Imagery must be in 8-bit jpeg format.

For orthomosaic images of coasts. For finding the water. Res-UNet model sets available for RGB imagery and the following classes:
0. other
1. water

<!-- ### ortho_2class_6410157
* Zenodo release: https://zenodo.org/record/6410157
* Residual UNets  -->

### ortho_2class_7574784
* [Coast Train](https://coasttrain.github.io/CoastTrain/) / NAIP
* 2 class [dataset](https://coasttrain.github.io/CoastTrain/docs/Version%201:%20March%202022/data) (water, other)
* Buscombe, Daniel. (2023). Doodleverse/Segmentation Zoo/Seg2Map Res-UNet models for CoastTrain water/other segmentation of RGB 768x768 orthomosaic images (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7574784


