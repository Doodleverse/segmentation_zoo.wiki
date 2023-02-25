<!-- ## :eight_spoked_asterisk: Models -->

These models have been made for the [Seg2Map](https://github.com/Doodleverse/seg2map) package for application of <=1m nadir and orthomosaic imagery


# :floppy_disk: Coast Train

* Coast Train is a dataset for segmentation of images of coastal environments
* [Coast Train](https://coasttrain.github.io/CoastTrain/) 
* [dataset](https://coasttrain.github.io/CoastTrain/docs/Version%201:%20March%202022/data) 

## Example labeled imagery:
![2018-09-PelicanIsland-ortho-rgb-5cm_05_01_ID3_overlay](https://user-images.githubusercontent.com/3596509/217079091-0408af7b-59ad-414f-8509-2707d3322b12.png)
![chunk1_m_2808028_nw_17_1_20151017_multiband_canaveral_site116_ID3_overlay](https://user-images.githubusercontent.com/3596509/217079094-80e9a4a4-4c31-408d-baf9-0a2b5a95e8a9.png)
![chunk1_m_3211714_se_11_1_20100503_multiband_ID1_overlay](https://user-images.githubusercontent.com/3596509/217079097-2501ebcb-47e5-438a-96eb-1f8020fbae1e.png)
![chunk1_m_4107022_nw_19_060_20180817_multiband_cape_cod_site191_ID3_overlay](https://user-images.githubusercontent.com/3596509/217079100-fb8d8cb4-df98-481c-b2f1-9cbdf5b83643.png)


#### 2-class / Orthomosaic + NAIP imagery
* Zenodo release: https://zenodo.org/record/7574784#.Y-FkUxzMLRY
* segmentation zoo model name: `orthoCT_2class_7574784`
* Buscombe, Daniel. (2023). Doodleverse/Segmentation Zoo/Seg2Map Res-UNet models for CoastTrain water/other segmentation of RGB 768x768 orthomosaic images (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7574784

Classes:
0. water
1. other

Training curve for the best model:

![ct_ortho_all_water_768_v6_trainhist_18](https://user-images.githubusercontent.com/3596509/217078566-a6720f16-7712-40f2-8844-94ff874e7161.png)

Some example validation outputs: 

![ct_ortho_all_water_768_v6_val_248](https://user-images.githubusercontent.com/3596509/217078906-5c9b3e06-d773-4ba2-8018-f69cde7fc012.png)
![ct_ortho_all_water_768_v6_val_287](https://user-images.githubusercontent.com/3596509/217078908-af41db1a-ccf7-4d14-9c09-8c4b202f43d6.png)
![ct_ortho_all_water_768_v6_val_311](https://user-images.githubusercontent.com/3596509/217078912-f59b6464-ba6a-4aeb-adcf-e87115dc7ca4.png)
![ct_ortho_all_water_768_v6_val_322](https://user-images.githubusercontent.com/3596509/217078915-6d0385fc-210b-451a-a954-fa1957ee9958.png)


#### 5-class / NAIP imagery
* Zenodo release: https://zenodo.org/record/7566992#.Y-FkURzMLRY
* segmentation zoo model name: `orthoCT_5class_7566992`
* Buscombe, Daniel. (2023). Doodleverse/Segmentation Zoo/Seg2Map Res-UNet models for CoastTrain/5-class segmentation of RGB 768x768 NAIP images (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7566992

Classes:
0. water
1. whitewater
2. sediment
3. bare terrain
4. other terrain

Training curve for the best model:

![ct_NAIP_5class_768_v5_trainhist_17](https://user-images.githubusercontent.com/3596509/217079577-4e5189cb-a89b-41fc-a2c6-de0e5ef2256a.png)

Some example validation outputs: 

![ct_NAIP_5class_768_v5_val_243](https://user-images.githubusercontent.com/3596509/217079711-7511ee9f-4127-447b-947b-9500bca5c0d7.png)
![ct_NAIP_5class_768_v5_val_245](https://user-images.githubusercontent.com/3596509/217079716-a8080834-27e8-4eb4-8003-bf30a779c94f.png)
![ct_NAIP_5class_768_v5_val_262](https://user-images.githubusercontent.com/3596509/217079717-8c0491d6-fcdc-4ca2-a84d-cdb8df1fa96e.png)
![ct_NAIP_5class_768_v5_val_273](https://user-images.githubusercontent.com/3596509/217079719-f24b8b97-32df-4b44-bf41-93364f136881.png)


#### 5-class SegFormer model / NAIP imagery
* Zenodo release: https://zenodo.org/record/7641708#.Y_pdB4DMJkg
* segmentation zoo model name: `orthoCT_5class_segformer_7641708`
* Buscombe, Daniel. (2023). Doodleverse/Segmentation Zoo/Seg2Map SegFormer models for CoastTrain/5-class segmentation of RGB 768x768 NAIP images (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7641708

Classes:
0. water
1. whitewater
2. sediment
3. bare terrain
4. other terrain

Training curve for the best model:

![](https://zenodo.org/record/7641708/files/ct_NAIP_5class_768_segformer_v3_trainhist_7.png)

Some example validation outputs: 

![ct_NAIP_5class_768_segformer_v3_val_55](https://user-images.githubusercontent.com/3596509/221378910-f0c79b72-0b08-43f2-99fe-eb20137672d7.png)
![ct_NAIP_5class_768_segformer_v3_val_60](https://user-images.githubusercontent.com/3596509/221378911-88c3d1ad-6356-45dd-9404-9d77d3b001bd.png)
![ct_NAIP_5class_768_segformer_v3_val_79](https://user-images.githubusercontent.com/3596509/221378912-35a21d60-74f4-4009-9c04-174e2dea2cbe.png)
![ct_NAIP_5class_768_segformer_v3_val_117](https://user-images.githubusercontent.com/3596509/221378913-37667218-5603-4aeb-9f5a-c8a0ef796814.png)
![ct_NAIP_5class_768_segformer_v3_val_121](https://user-images.githubusercontent.com/3596509/221378915-5f2b87c7-2453-41b4-8664-aa4941a3140d.png)


#### 8-class / NAIP imagery
* Zenodo release: https://zenodo.org/record/7570583#.Y-FkUhzMLRY
* segmentation zoo model name: `orthoCT_8class_7570583`
* Buscombe, Daniel. (2023). Doodleverse/Segmentation Zoo/Seg2Map Res-UNet models for CoastTrain/8-class segmentation of RGB 768x768 NAIP images (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7570583

Classes:
0. water
1. whitewater
2. sediment
3. other_bare_natural_terrain
4. marsh_vegetation
5. terrestrial_vegetation
6. agricultural
7. development

Training curve for the best model:

![ct_NAIP_8class_768_v5_trainhist_16](https://user-images.githubusercontent.com/3596509/217079855-49b198b8-39a2-405b-b85e-a13eae32a9a9.png)

Some example validation outputs: 

![ct_NAIP_8class_768_v5_val_246](https://user-images.githubusercontent.com/3596509/217080064-0a87a523-3009-4f97-b8ae-479b5db531c2.png)
![ct_NAIP_8class_768_v5_val_256](https://user-images.githubusercontent.com/3596509/217080070-c9d39baf-a377-4b5f-a035-75a909d34461.png)
![ct_NAIP_8class_768_v5_val_262](https://user-images.githubusercontent.com/3596509/217080072-4a5f3c58-481a-4df5-bf05-91f8152dcc3c.png)
![ct_NAIP_8class_768_v5_val_283](https://user-images.githubusercontent.com/3596509/217080076-53c689be-6a2d-4bf3-9cc0-4dad63509df8.png)


#### 8-class SegFormer model / NAIP imagery
* Zenodo release: https://doi.org/10.5281/zenodo.7641724
* segmentation zoo model name: `orthoCT_8class_segformer_7641724`
* Buscombe, Daniel. (2023). Doodleverse/Segmentation Zoo/Seg2Map SegFormer models for CoastTrain/8-class segmentation of RGB 768x768 NAIP images (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7641724

Classes:
0. water
1. whitewater
2. sediment
3. other_bare_natural_terrain
4. marsh_vegetation
5. terrestrial_vegetation
6. agricultural
7. development

Training curve for the best model:

![](https://zenodo.org/record/7641724/files/ct_NAIP_8class_768_segformer_v3_trainhist_7.png)

Some example validation outputs: 

![ct_NAIP_8class_768_segformer_v3_val_51](https://user-images.githubusercontent.com/3596509/221378780-bc1755f0-47ae-4395-b5d3-83a0d1c64c05.png)
![ct_NAIP_8class_768_segformer_v3_val_58](https://user-images.githubusercontent.com/3596509/221378781-23fa056c-a2c4-4dbd-8b8b-c1b644700136.png)
![ct_NAIP_8class_768_segformer_v3_val_68](https://user-images.githubusercontent.com/3596509/221378782-f471b7d3-08d4-4843-875e-b66f3123122f.png)
![ct_NAIP_8class_768_segformer_v3_val_77](https://user-images.githubusercontent.com/3596509/221378784-147b3c31-90ed-4fa8-9b84-c150d27faa15.png)
![ct_NAIP_8class_768_segformer_v3_val_79](https://user-images.githubusercontent.com/3596509/221378786-51bafc54-357f-4f51-a365-5a6a6318df6c.png)
![ct_NAIP_8class_768_segformer_v3_val_99](https://user-images.githubusercontent.com/3596509/221378787-00ac0f6d-7856-43bb-8dc9-f1b561320fed.png)



# :floppy_disk: Chesapeake

* Chesapeake is a dataset for generic/coastal landuse/cover mapping on high-resolution orthomosaic imagery
* [Chesapeake Landcover](https://lila.science/datasets/chesapeakelandcover) (CCLC) / NAIP
* 7 class [dataset](https://lila.science/datasets/chesapeakelandcover) (water, tree canopy / forest, low vegetation / field, barren land, impervious (other), impervious (road), no data)
* Robinson C, Hou L, Malkin K, Soobitsky R, Czawlytko J, Dilkina B, Jojic N. Large Scale High-Resolution Land Cover Mapping with Multi-Resolution Data. Proceedings of the 2019 Conference on Computer Vision and Pattern Recognition (CVPR 2019)
* Classes:
0. water
1. tree_canopy_forest
2. low_vegetation_field
3. barren land
4. impervious_other
5. impervious_road
6. no_data

## Example labeled imagery

![m_3607632_ne_18_1_naip-old-2_overlay](https://user-images.githubusercontent.com/3596509/217086954-2926c9d9-c03b-4e30-9cd6-80ec83490318.png)
![m_3707549_ne_18_1_naip-old-1_overlay](https://user-images.githubusercontent.com/3596509/217086964-77255495-169c-45c8-b621-a04307c1709b.png)
![m_3707602_sw_18_1_naip-old-0_overlay](https://user-images.githubusercontent.com/3596509/217086976-cc881667-e661-470e-a186-0cbf10c1461c.png)
![m_3707626_nw_18_1_naip-old-2_overlay](https://user-images.githubusercontent.com/3596509/217086988-752c6c70-0d66-4200-a95b-f6940cc6e373.png)

### Model for 7 classes, 512x512 imagery
* Zenodo release: https://zenodo.org/record/7576904#.Y-FnkRzMLRY
* segmentation zoo model name: `chesapeake_7class_7576904`
* Buscombe, Daniel. (2023). Doodleverse/Segmentation Zoo/Seg2Map Res-UNet models for Chesapeake/7-class segmentation of RGB 512x512 high-res. images (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7576904

Training curve for the best model:

![ches_7class_naipRGB_512_v5_trainhist_24](https://user-images.githubusercontent.com/3596509/217083053-a0307424-e408-4456-ace1-72540b35cb19.png)

Some example validation outputs: 

![ches_7class_naipRGB_512_v5_val_367](https://user-images.githubusercontent.com/3596509/217086529-18df5d3b-5748-463c-af75-d0315b7850ef.png)
![ches_7class_naipRGB_512_v5_val_445](https://user-images.githubusercontent.com/3596509/217086535-e98a3ec8-2a22-4eaa-95f4-490bcb4269ce.png)
![ches_7class_naipRGB_512_v5_val_446](https://user-images.githubusercontent.com/3596509/217086543-30251991-12fe-4f8e-9465-65116139c41a.png)
![ches_7class_naipRGB_512_v5_val_447](https://user-images.githubusercontent.com/3596509/217086551-7424e9ee-2ab0-43c2-98bd-44c786d900ec.png)


### Segformer model for 7 classes, 512x512 imagery
* Zenodo release: https://zenodo.org/record/7677506#.Y_pdBIDMJkg
* segmentation zoo model name: `chesapeake_7class_segformer_7677506`
* Buscombe, Daniel. (2023). Doodleverse/Segmentation Zoo/Seg2Map Segformer models for Chesapeake/7-class segmentation of RGB 512x512 high-res. images (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7677506

Training curve for the best model:

![](https://zenodo.org/record/7677506/files/ches_7class_naipRGB_512_segformer_v3_trainhist_16.png?download=1)

Some example validation outputs: 

![ches_7class_naipRGB_512_segformer_v3_val_245](https://user-images.githubusercontent.com/3596509/221378988-8530f5ff-ef52-46b3-82d3-e29f40c2c538.png)
![ches_7class_naipRGB_512_segformer_v3_val_260](https://user-images.githubusercontent.com/3596509/221378989-6ce2daee-43e6-4476-bee6-d50542081ad9.png)
![ches_7class_naipRGB_512_segformer_v3_val_280](https://user-images.githubusercontent.com/3596509/221378990-fd2a3821-ddd0-4f7d-89d6-7e0f638e0bd9.png)
![ches_7class_naipRGB_512_segformer_v3_val_286](https://user-images.githubusercontent.com/3596509/221378993-95d4660b-6c01-47fe-9081-a2b93cd8d5b5.png)
![ches_7class_naipRGB_512_segformer_v3_val_319](https://user-images.githubusercontent.com/3596509/221378994-4d443617-5300-4be9-ba97-19754c67a5dd.png)


# :floppy_disk: Barrier Islands

* BarrierIslands is a dataset for segmentation of images of coastal barrier island environments
* [dataset](https://www.sciencebase.gov/catalog/item/5d5ece47e4b01d82ce961e36)
* [paper](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0209986)


## Example labeled imagery


## Model for 768x512 imagery
* Zenodo release: forhcoming
* model citation: forthcoming
* segmentation zoo model name: 

Training curve for the best model: 


Some example validation outputs:

