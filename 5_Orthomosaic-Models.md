<!-- ## :eight_spoked_asterisk: Models -->

These models have been made for the [Seg2Map](https://github.com/Doodleverse/seg2map) package for application of <=1m nadir and orthomosaic imagery


# :floppy_disk: enviroatlas

* EnviroAtlas is a dataset for generic landuse/cover segmentation of high-resolution orthomosaic/satellite imagery. Classes:

0. nodata
1. water
2. impervious
3. barren
4. trees
5. herbaceous
6. shrubland

* [EnviroAtlas dataset](https://zenodo.org/record/6268150#.Y9H3vxzMLRZ) 

## Example labeled imagery

![3009726_sw_a_naip-3_overlay](https://user-images.githubusercontent.com/3596509/217091134-a5a74c7d-4ad8-4898-9373-c09dcac57bb0.png)
![3009742_nw_a_naip-3_overlay](https://user-images.githubusercontent.com/3596509/217091145-170a1652-b3cf-4518-957a-179b978a6063.png)
![3311117_nw_a_naip-0_overlay](https://user-images.githubusercontent.com/3596509/217091151-0511ab3f-e5c8-4b06-a809-531b7b1a8034.png)
![3311223_se_a_naip-0_overlay](https://user-images.githubusercontent.com/3596509/217091153-30ad000e-82da-404e-8ba7-2eda6f73b2d5.png)
![4008040_ne_a_naip-3_overlay](https://user-images.githubusercontent.com/3596509/217091157-9626fc8c-3004-4c5b-ae1f-ef9642975261.png)
![4008040_sw_a_naip-1_overlay](https://user-images.githubusercontent.com/3596509/217091166-d4838ea5-4569-4f75-8820-a6acc0ea1bae.png)


### Models for 6-class / 512x512 imagery
* Zenodo release: https://zenodo.org/record/7576909#.Y-FvcxzMLRY
* Buscombe, Daniel. (2023). Doodleverse/Segmentation Zoo/Seg2Map Res-UNet models for EnviroAtlas/6-class segmentation of RGB 512x512 high-res. images (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7576909
* segmentation zoo model name: `enviroatlas_6class_7576909`

Training curve for the best model:

![enviroatlas_1m_RGB_512_v1_trainhist_24](https://user-images.githubusercontent.com/3596509/217091206-2a7d5175-d31a-46fc-8684-47e952043b65.png)

Some example validation outputs:

![enviroatlas_1m_RGB_512_v1_val_429](https://user-images.githubusercontent.com/3596509/217091377-9e0a13a0-ce65-42d0-9780-f4eacab1a2a5.png)
![enviroatlas_1m_RGB_512_v1_val_433](https://user-images.githubusercontent.com/3596509/217091380-07e5c0db-8e8a-4cf7-9184-7f49ff3103d3.png)
![enviroatlas_1m_RGB_512_v1_val_449](https://user-images.githubusercontent.com/3596509/217091382-0885de98-cfaa-4b0c-8375-4c7f028c6aeb.png)
![enviroatlas_1m_RGB_512_v1_val_394](https://user-images.githubusercontent.com/3596509/217091375-5be0036a-fb0a-4737-ae5e-6a8b73ca5148.png)


# :floppy_disk: open earth map

* OpenEarthNet is a dataset for generic landuse/cover segmentation of high-resolution orthomosaic imagery. Classes:

0. bareland
1. rangeland
2. development
3. road
4. tree
5. water
6. agricultural
7. building
8. nodata

* [OpenEarthMap](https://open-earth-map.org/) 
* 9 class [dataset](https://zenodo.org/record/7223446#.Y9IN2BzMLRY) (bareland, rangeland, dev., road, tree, water, ag., building, nodata)

## Example labeled imagery
![aachen_4_overlay](https://user-images.githubusercontent.com/3596509/217089029-688120e9-8030-4a98-948a-d90a9d38a84b.png)
![aachen_46_overlay](https://user-images.githubusercontent.com/3596509/217089036-206fd879-590f-44b9-a9d5-279fe5b9b846.png)
![abancay_11_overlay](https://user-images.githubusercontent.com/3596509/217089042-96d3d13e-a337-448a-aaac-3250a6078ef5.png)
![abancay_32_overlay](https://user-images.githubusercontent.com/3596509/217089052-9ebf878c-081c-4e58-80c2-76bd5cc887f1.png)
![accra_13_overlay](https://user-images.githubusercontent.com/3596509/217089059-108246f3-88cb-4c76-90b6-51eb7aca9d53.png)


### Model for 9-classes / 512x512 imagery
* Zenodo release: https://zenodo.org/record/7576894#.Y-FsiRzMLRY
* Buscombe, Daniel. (2023). Doodleverse/Segmentation Zoo/Seg2Map Res-UNet models for OpenEarthMap/9-class segmentation of RGB 512x512 high-res. images (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7576894
* segmentation zoo model name: `openearthmap_9class_7576894`

Training curve for the best model: 

![OpenEarthMap_9class_RGB_512_v4_trainhist_24](https://user-images.githubusercontent.com/3596509/217090010-7bb247d9-b78e-467e-b03d-54c31a0d319a.png)

Some example validation outputs: 

![OpenEarthMap_9class_RGB_512_v4_val_471](https://user-images.githubusercontent.com/3596509/217090116-f794a787-9135-4b7f-a57e-4ea561c9c2db.png)
![OpenEarthMap_9class_RGB_512_v4_val_474](https://user-images.githubusercontent.com/3596509/217090122-99938524-f7ee-4eaa-bd65-2ac627bcead4.png)
![OpenEarthMap_9class_RGB_512_v4_val_475](https://user-images.githubusercontent.com/3596509/217090123-2a1fe58d-2c7d-4e30-a42b-c2e84327adfc.png)
![OpenEarthMap_9class_RGB_512_v4_val_478](https://user-images.githubusercontent.com/3596509/217090126-5bcc9801-096e-4ed2-b482-5760b0bf1265.png)
![OpenEarthMap_9class_RGB_512_v4_val_466](https://user-images.githubusercontent.com/3596509/217090130-036750d1-aeaa-4fdc-ac2b-8724c9c6297f.png)



# :floppy_disk: deepglobe

* DeepGlobe is a dataset for generic landuse/cover segmentation of high-resolution orthomosaic/satellite imagery. Classes:

0. urban
1. agricultural
2. rangeland
3. forest
4. water
5. bare
6. unknown

* [DeepGlobe](https://arxiv.org/abs/1805.06561) / aerial / high-res. sat
* 7 class [dataset](https://www.kaggle.com/datasets/balraj98/deepglobe-land-cover-classification-dataset) (urban, ag., rangeland, forest, water, bare, unknown)

## Example labeled imagery

![6399_sat_overlay](https://user-images.githubusercontent.com/3596509/217089605-4b787174-613d-433b-968b-b97534364788.png)
![10452_sat_overlay](https://user-images.githubusercontent.com/3596509/217089609-1d311b78-6ee7-4a19-a7eb-bd1baeaff029.png)
![15573_sat_overlay](https://user-images.githubusercontent.com/3596509/217089613-b3752ed5-b500-4b40-9e9b-b209e6eb61ac.png)
![28935_sat_overlay](https://user-images.githubusercontent.com/3596509/217089616-00016613-e0b5-4804-bac4-52f7aa792495.png)
![33573_sat_overlay](https://user-images.githubusercontent.com/3596509/217089618-5e4cd93d-6395-4cbd-b24a-2d3616dc320b.png)


### 512x512 imagery
* Zenodo release: https://zenodo.org/record/7576898#.Y-FtUBzMLRY
* Buscombe, Daniel. (2023). Doodleverse/Segmentation Zoo/Seg2Map Res-UNet models for DeepGlobe/7-class segmentation of RGB 512x512 high-res. images (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7576898
* segmentation zoo model name: `deepglobe_7class_7576898`

Training curve for the best model:

![deepglobe_naipRGB_512_v6_trainhist_24](https://user-images.githubusercontent.com/3596509/217090327-a1ccb56f-b61b-4896-b496-f6d2f02aa2aa.png)

Some example validation outputs:

![deepglobe_naipRGB_512_v6_val_324](https://user-images.githubusercontent.com/3596509/217090454-a88524fc-80ad-4a8b-ab2d-f4d5a5eef07a.png)
![deepglobe_naipRGB_512_v6_val_288](https://user-images.githubusercontent.com/3596509/217090456-d51c3bed-dc63-4b6f-854b-237214e14dfb.png)
![deepglobe_naipRGB_512_v6_val_294](https://user-images.githubusercontent.com/3596509/217090457-44356043-6458-4fe6-9712-47e44df65a99.png)
![deepglobe_naipRGB_512_v6_val_306](https://user-images.githubusercontent.com/3596509/217090459-e5336fc3-3751-4632-988f-7d0485b038cf.png)
![deepglobe_naipRGB_512_v6_val_309](https://user-images.githubusercontent.com/3596509/217090461-232692ca-6c58-4dcc-9a30-9089fd713962.png)


# :floppy_disk: AAAI-buildings

* AAAI-Buildings is a dataset for segmentation of buildings in hurricane-affected areas in high-resolution imagery. A dataset of high resolution (m) orthorectified aerial imagery, labeled according to the following classes:
1. Other
2. Building
3. Flooded Building

* dataset: https://github.com/FrontierDevelopmentLab/multi3net
* dataset citation: Rudner, T. G. J.; Rußwurm, M.; Fil, J.; Pelich, R.; Bischke, B.; Kopačková, V.; Biliński, P. Segmenting Flooded Buildings via Fusion of Multiresolution, Multisensor, and Multitemporal Satellite Imagery. In AAAI 2019. https://arxiv.org/pdf/1812.01756.pdf

## Example labeled imagery

![formodelnoaug_ex1](https://user-images.githubusercontent.com/3596509/221050310-9d525298-d06c-4499-8c1b-32b3b815e8d1.png)
![formodelnoaug_ex14](https://user-images.githubusercontent.com/3596509/221050320-5c5eefcc-b804-4598-90d2-37064a91b902.png)
![formodelnoaug_ex27](https://user-images.githubusercontent.com/3596509/221050326-f25f5de7-4b9c-47ae-a5fb-e106264ad657.png)
![formodelnoaug_ex51](https://user-images.githubusercontent.com/3596509/221050330-56e7b8b4-3b0a-402e-bd67-0b08ec8aba32.png)
![formodelnoaug_ex64](https://user-images.githubusercontent.com/3596509/221050341-3f5fb7a8-29c1-4b1d-a76d-8d8b665e4458.png)

## Model for 1024x1024 imagery, building/no-building
* Zenodo release: https://doi.org/10.5281/zenodo.7607895
* model citation: Doodleverse/Segmentation Zoo/Seg2Map Res-UNet models for segmentation of buildings of RGB 1024x1024 high-res. images (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7607895
* segmentation zoo model name: `aaai_building_7607895`
* Classes:
1. Other
2. Building

Training curve for the best model: 

![](https://zenodo.org/record/7622733/files/aaai_flood_RGB_1024_v1_trainhist_7.png)

Some example validation outputs:

![aaai_RGB_1024_v1_val_92](https://user-images.githubusercontent.com/3596509/221050547-95e238bf-35b2-4336-906c-c0ca84202765.png)
![aaai_RGB_1024_v1_val_103](https://user-images.githubusercontent.com/3596509/221050556-3cf0f4a5-601b-4a42-9055-d14f429afe6e.png)
![aaai_RGB_1024_v1_val_114](https://user-images.githubusercontent.com/3596509/221050563-d1d05884-e1d8-4277-bf9b-a80749f46d28.png)
![aaai_RGB_1024_v1_val_125](https://user-images.githubusercontent.com/3596509/221050569-8934af98-5a0d-4951-8bc3-c4b17cfe35a2.png)
![aaai_RGB_1024_v1_val_136](https://user-images.githubusercontent.com/3596509/221050578-78728241-c9a5-48f8-b11a-fbb57480ac99.png)


## Model for 1024x1024 imagery, flooded-building/other
* Zenodo release: https://doi.org/10.5281/zenodo.7622733
* model citation: Buscombe, Daniel. (2023). Doodleverse/Segmentation Zoo/Seg2Map Res-UNet models for segmentation of AAAI/flooded buildings in RGB 1024x1024 high-res. images (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7622733
* segmentation zoo model name: `aaai_floodedbuildings_7622733`
* Classes:
1. Other
2. Flooded Building

Training curve for the best model: 

![](https://zenodo.org/record/7622733/files/aaai_flood_RGB_1024_v1_trainhist_7.png)

Some example validation outputs:

![aaai_flood_RGB_1024_v1_val_68](https://user-images.githubusercontent.com/3596509/221050781-7d5bc482-766f-4bc4-9ff8-8a202074e496.png)
![aaai_flood_RGB_1024_v1_val_71](https://user-images.githubusercontent.com/3596509/221050788-92668eb5-b69b-4b67-82bc-890f0f681c8b.png)
![aaai_flood_RGB_1024_v1_val_89](https://user-images.githubusercontent.com/3596509/221050793-0b0ea3c1-12ed-4567-b86c-fd8d54d669aa.png)
![aaai_flood_RGB_1024_v1_val_92](https://user-images.githubusercontent.com/3596509/221050799-74ad1d3d-7992-4012-80b2-69efd814e87a.png)
![aaai_flood_RGB_1024_v1_val_136](https://user-images.githubusercontent.com/3596509/221050802-9ce9789a-5f1e-4d04-bd40-db79c9a7c4f8.png)



# :floppy_disk: XBD

* XBD-hurricanes subset is a dataset for segmentation of buildings in hurricane-affected areas in high-resolution imagery. A dataset of high resolution (cm - m) oblique aerial imagery, labeled according to the following classes:
1. No-damage
2. Minor-damage
3. Major-damage
4. No-building

* dataset: https://arxiv.org/abs/1911.09296
* dataset citation: Ritwik Gupta, Bryce Goodman, Nirav Patel, Ricky Hosfelt, Sandra Sajeev, Eric Heim, Jigar Doshi, Keane Lucas, Howie Choset, and Matthew Gaston. Creating xbd: A dataset for assessing building damage from satellite imagery. In Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR) Workshops, June 2019. https://arxiv.org/abs/1911.09296

## Example labeled imagery

![formodelnoaug_ex28](https://user-images.githubusercontent.com/3596509/217091903-315455bf-6e43-42c7-ad4d-629d2e27d25e.png)
![formodelnoaug_ex58](https://user-images.githubusercontent.com/3596509/217091907-77f7e4af-00ea-4a06-ba69-4cc78c9e2991.png)
![formodelnoaug_ex76](https://user-images.githubusercontent.com/3596509/217091909-4463d029-6ddb-4614-83ec-109acd5cc320.png)


## Model for 768x768 imagery, building/no-building
* Zenodo release: https://zenodo.org/record/7613212
* model citation: Buscombe, Daniel. (2023). Doodleverse/Segmentation Zoo/Seg2Map SegFormer models for segmentation of xBD/buildings in RGB 768x768 high-res. images (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7613212
* segmentation zoo model name: `xbd_building_7613212`
* classes: 1. other, 2. building


Training curve for the best model: 

![](https://zenodo.org/record/7613212/files/xbd_building_RGB_768_v4_trainhist_7.png)

Some example validation outputs:

![xbd_building_RGB_768_v4_val_93](https://user-images.githubusercontent.com/3596509/221050056-9053fe54-a49c-40f5-8207-5ae5bd5f6a91.png)
![xbd_building_RGB_768_v4_val_97](https://user-images.githubusercontent.com/3596509/221050059-eda3f4c1-0210-4576-a812-dd57e27882d9.png)
![xbd_building_RGB_768_v4_val_104](https://user-images.githubusercontent.com/3596509/221050062-77ec821f-47d4-4097-9fa9-591da88d8c5f.png)
![xbd_building_RGB_768_v4_val_132](https://user-images.githubusercontent.com/3596509/221050063-7536f401-8356-4660-a170-2b510eeeffec.png)
![xbd_building_RGB_768_v4_val_137](https://user-images.githubusercontent.com/3596509/221050064-008c5a9c-e8f7-43a0-a6a5-2cb4f0139b42.png)


## Model for 768x768 imagery, building damage
* Zenodo release: https://doi.org/10.5281/zenodo.7613175
* model citation: Buscombe, Daniel. (2023). Doodleverse/Segmentation Zoo/Seg2Map SegFormer models for segmentation of xBD/damaged buildings in RGB 768x768 high-res. images (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7613175
* segmentation zoo model name: `xbd_damagedbuilding_7613175`
* classes: 1. no-damage, 2. minor-damage, 3. major-damage, 4. no building


Training curve for the best model: 

![](https://zenodo.org/record/7613175/files/xbd_RGB_768_v3_trainhist_7.png)

Some example validation outputs:

![xbd_RGB_768_v3_val_73](https://user-images.githubusercontent.com/3596509/221049903-a967131a-347b-4921-9cf2-6855eaf59d79.png)
![xbd_RGB_768_v3_val_84](https://user-images.githubusercontent.com/3596509/221049906-73fab961-2842-441b-934c-ee90b06d0086.png)
![xbd_RGB_768_v3_val_112](https://user-images.githubusercontent.com/3596509/221049914-c5d53b26-0561-441d-8d99-8d87844c2b11.png)
![xbd_RGB_768_v3_val_113](https://user-images.githubusercontent.com/3596509/221049918-52597fac-09ab-4e57-9276-bf2350c7ac98.png)
![xbd_RGB_768_v3_val_127](https://user-images.githubusercontent.com/3596509/221049921-559066bc-7f57-4ee0-a6d4-814070111e47.png)

