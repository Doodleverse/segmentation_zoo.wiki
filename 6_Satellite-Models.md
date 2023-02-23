
<!-- ## :eight_spoked_asterisk: Models -->

These models have been made for the [CoastSeg](https://github.com/SatelliteShorelines/CoastSeg) package for Landsat and Sentinel-2 imagery. Imagery must be in 8-bit jpeg format. 


# :floppy_disk: 2-class

* A dataset of high resolution (cm - m) oblique aerial imagery, labeled according to the following classes:
1. Water
2. Other
* dataset: https://zenodo.org/record/7384242#.Y_flBoDMLRY
* dataset citation: Buscombe, Daniel. (2022). Images and 2-class labels for semantic segmentation of Sentinel-2 and Landsat RGB satellite images of coasts (water, other) (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7384242

## Example labeled imagery

![formodelnoaug_ex16](https://user-images.githubusercontent.com/3596509/221051759-167ec8c5-c1cf-407e-a806-e8465e1869d2.png)
![formodelnoaug_ex23](https://user-images.githubusercontent.com/3596509/221051763-39274e41-559d-411b-b03b-84aef332d167.png)
![formodelnoaug_ex47](https://user-images.githubusercontent.com/3596509/221051764-c9a27b03-4fd3-454d-af95-b0d5d228cf52.png)
![formodelnoaug_ex64](https://user-images.githubusercontent.com/3596509/221051765-b9a7bee9-afb7-4c87-8d81-66c8e100982a.png)
![formodelnoaug_ex71](https://user-images.githubusercontent.com/3596509/221051767-1450e3d1-444a-48bf-b8c2-0a4c70b76e38.png)


## Model for 512x512 RGB imagery
* Zenodo release: https://zenodo.org/record/7448405
* model citation: Buscombe, Daniel. (2022). Doodleverse/Segmentation Zoo Res-UNet models for 2-class (water, other) segmentation of Sentinel-2 and Landsat-7/8 3-band (RGB) images of coasts. (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7448405
* segmentation zoo model name: `sat_RGB_2class_7448405`

Training curve for the best model: 

![](https://zenodo.org/record/7448405/files/sat2class_rgb_512_v5_trainhist_16.png)

Some example validation outputs:

![sat2class_rgb_512_v5_val_315](https://user-images.githubusercontent.com/3596509/221051869-6b583f52-9a47-4896-a6ca-2fed6514d7f5.png)
![sat2class_rgb_512_v5_val_316](https://user-images.githubusercontent.com/3596509/221051872-42da2e1a-3bd2-4fad-9df1-a8922dffb415.png)
![sat2class_rgb_512_v5_val_317](https://user-images.githubusercontent.com/3596509/221051873-9deb91d5-e0ab-46f0-9438-cc21e0d21bc2.png)
![sat2class_rgb_512_v5_val_318](https://user-images.githubusercontent.com/3596509/221051876-d75d7834-09af-4b35-aa00-ff9cd39e4096.png)
![sat2class_rgb_512_v5_val_319](https://user-images.githubusercontent.com/3596509/221051879-3aa35dc4-2830-4a20-872b-6faab0a1fed3.png)



## Model for 512x512 RGB+NIR+SWIR imagery
* Zenodo release: https://zenodo.org/record/7448390
* model citation: Buscombe, Daniel. (2022). Doodleverse/Segmentation Zoo Res-UNet models for 2-class (water, other) segmentation of Sentinel-2 and Landsat-7/8 5-band (RGB+NIR+SWIR) images of coasts. (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7448390
* segmentation zoo model name: `sat_5band_2class_7448390`

Training curve for the best model: 
![](https://zenodo.org/record/7448390/files/sat2class_5d_512_v4_trainhist_32.png)

Some example validation outputs:

![sat2class_5d_512_v4_val_635](https://user-images.githubusercontent.com/3596509/221051970-7c01f1cb-97f1-4cde-9d8a-3ba45986ffe1.png)
![sat2class_5d_512_v4_val_636](https://user-images.githubusercontent.com/3596509/221051976-e8817531-fc3b-4238-82ad-7cae79082400.png)
![sat2class_5d_512_v4_val_637](https://user-images.githubusercontent.com/3596509/221051978-f2e6478e-e200-46eb-97ac-3c5631c23dfc.png)
![sat2class_5d_512_v4_val_638](https://user-images.githubusercontent.com/3596509/221051982-0312d3b5-7bfb-49e9-8875-710cbccb8979.png)
![sat2class_5d_512_v4_val_639](https://user-images.githubusercontent.com/3596509/221051984-63111eb2-718f-459f-9353-8627de0b19cd.png)



## Model for 512x512 NDWI imagery
* Zenodo release: https://zenodo.org/record/7557072
* model citation: Buscombe, Daniel. (2023). Doodleverse/Segmentation Zoo Res-UNet models for 2-class (water, other) segmentation of Sentinel-2 and Landsat-7/8 1-band NDWI images of coasts. (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7557072
* segmentation zoo model name: `sat_NDWI_2class_7557072`

Training curve for the best model: 
![](https://zenodo.org/record/7557072/files/sat2class_ndwi_512_v5_trainhist_40.png)

Some example validation outputs:

![sat2class_ndwi_512_v5_val_795](https://user-images.githubusercontent.com/3596509/221052060-25473c2f-8ff1-41ee-bcf4-71e488e2865a.png)
![sat2class_ndwi_512_v5_val_796](https://user-images.githubusercontent.com/3596509/221052061-c92272d1-7087-48ad-8f3d-99d2f281d282.png)
![sat2class_ndwi_512_v5_val_797](https://user-images.githubusercontent.com/3596509/221052062-578e5655-653b-40e7-9cc5-b9ea366e5ffa.png)
![sat2class_ndwi_512_v5_val_798](https://user-images.githubusercontent.com/3596509/221052064-a4a4ea28-315e-4bc8-be48-c6be28df419a.png)
![sat2class_ndwi_512_v5_val_799](https://user-images.githubusercontent.com/3596509/221052066-e2803477-f9a2-4642-b9b3-d2bbb5e70b61.png)

## Model for 512x512 MNDWI imagery
* Zenodo release: https://zenodo.org/record/7557080
* model citation: Buscombe, Daniel. (2023). Doodleverse/Segmentation Zoo Res-UNet models for 2-class (water, other) segmentation of Sentinel-2 and Landsat-7/8 1-band MNDWI images of coasts. (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7557080
* segmentation zoo model name: `sat_MNDWI_2class_7557080`

Training curve for the best model: 
![](https://zenodo.org/record/7557080/files/sat2class_mndwi_512_v5_trainhist_40.png)

Some example validation outputs:

![sat2class_mndwi_512_v5_val_795](https://user-images.githubusercontent.com/3596509/221052141-e7f6ca0b-1c6b-4f13-89fa-05779e7704b2.png)
![sat2class_mndwi_512_v5_val_796](https://user-images.githubusercontent.com/3596509/221052144-981cc63e-4351-4e92-8799-3a0b586960fd.png)
![sat2class_mndwi_512_v5_val_797](https://user-images.githubusercontent.com/3596509/221052145-de334c58-0b8e-46f6-961f-3b90e6b604a1.png)
![sat2class_mndwi_512_v5_val_798](https://user-images.githubusercontent.com/3596509/221052148-c5b56ddc-e019-4a7e-b497-cd87d3f107a1.png)
![sat2class_mndwi_512_v5_val_799](https://user-images.githubusercontent.com/3596509/221052149-4084b2b3-260f-454b-bc30-d746b0b4d91a.png)


# :floppy_disk: 4-class

* A dataset of high resolution (cm - m) oblique aerial imagery, labeled according to the following classes:
1. Water
2. Whitewater
3. Sediment
4. Other

* dataset: https://zenodo.org/record/7335647#.Y_fk6IDMLRY
* dataset citation: Buscombe, Daniel, Goldstein, Evan, Bernier, Julie, Bosse, Stephen, Colacicco, Rosa, Corak, Nick, Fitzpatrick, Sharon, del Jesús González Guillén, Anais, Ku, Venus, Paprocki, Julie, Platt, Lindsay, Steele, Bethel, Wright, Kyle, & Yasin, Brandon. (2022). Images and 4-class labels for semantic segmentation of Sentinel-2 and Landsat RGB satellite images of coasts (water, whitewater, sediment, other) (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7335647

## Example labeled imagery

![formodelnoaug_ex3](https://user-images.githubusercontent.com/3596509/221052325-160127d9-65ce-4bdd-a834-c3eb664a1024.png)
![formodelnoaug_ex11](https://user-images.githubusercontent.com/3596509/221052331-0e81e255-2151-43e9-aea4-9bbac100ab2e.png)
![formodelnoaug_ex15](https://user-images.githubusercontent.com/3596509/221052333-421d1984-1129-4d8b-ab35-e270fa344d53.png)
![formodelnoaug_ex17](https://user-images.githubusercontent.com/3596509/221052337-be28cb78-082d-4007-9f07-c54ee4d0f5bb.png)
![formodelnoaug_ex79](https://user-images.githubusercontent.com/3596509/221052339-853edd8f-3588-4897-87d3-63d8d6827161.png)


## Model for 512x512 RGB imagery
* Zenodo release: https://zenodo.org/record/6950472
* model citation: Buscombe, Daniel. (2022). Doodleverse/Segmentation Zoo Res-UNet models for 4-class (water, whitewater, sediment and other) segmentation of Sentinel-2 and Landsat-7/8 3-band (RGB) images of coasts. (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.6950472
* segmentation zoo model name: `sat_RGB_4class_6950472`

Training curve for the best model: 
![](https://zenodo.org/record/6950472/files/sat4class_rgb_512_v1_trainhist_32.png)

Some example validation outputs:

![sat4class_rgb_512_v1_val_635](https://user-images.githubusercontent.com/3596509/221052406-270bf35c-89ed-4779-9be0-6169b383ba76.png)
![sat4class_rgb_512_v1_val_636](https://user-images.githubusercontent.com/3596509/221052408-6a843501-f666-4a6c-b53a-019789e5238f.png)
![sat4class_rgb_512_v1_val_637](https://user-images.githubusercontent.com/3596509/221052409-352be097-42a3-4680-aa22-a83ae3561ff6.png)
![sat4class_rgb_512_v1_val_638](https://user-images.githubusercontent.com/3596509/221052410-cdfdf9ed-d2d7-4fde-9e28-71f91f6d144f.png)
![sat4class_rgb_512_v1_val_639](https://user-images.githubusercontent.com/3596509/221052412-639d0fd4-adfb-419b-976b-f929f6bba1ca.png)


## Model for 512x512 RGB+NIR+SWIR imagery
* Zenodo release: https://zenodo.org/record/7344606
* model citation: Buscombe, Daniel. (2022). Doodleverse/Segmentation Zoo Res-UNet models for 4-class (water, whitewater, sediment and other) segmentation of Sentinel-2 and Landsat-7/8 5-band (RGB+NIR+SWIR) images of coasts. (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7344606
* segmentation zoo model name: `sat_5band_4class_7344606`


Training curve for the best model: 
![](https://zenodo.org/record/7344606/files/sat4class_5d_512_v1_trainhist_32.png)

Some example validation outputs:

![sat4class_5d_512_v1_val_635](https://user-images.githubusercontent.com/3596509/221052477-660ae2b0-ed5e-4fcc-86e0-bc514cde7636.png)
![sat4class_5d_512_v1_val_636](https://user-images.githubusercontent.com/3596509/221052478-26466c85-ed98-4e7c-b104-b4c07514cfb8.png)
![sat4class_5d_512_v1_val_637](https://user-images.githubusercontent.com/3596509/221052481-9d178d8a-9d3a-42c8-a89e-864a5f63c076.png)
![sat4class_5d_512_v1_val_638](https://user-images.githubusercontent.com/3596509/221052483-3b8b942f-e457-4aae-b5ce-52483ac83a66.png)
![sat4class_5d_512_v1_val_639](https://user-images.githubusercontent.com/3596509/221052485-8d595428-b7b0-4465-88d7-f7b8c7b66ad0.png)


## Model for 512x512 R+G+B+NIR+SWIR+NDWI+MNDW imagery
* Zenodo release: https://zenodo.org/record/7358284
* model citation: Buscombe, Daniel. (2022). Doodleverse/Segmentation Zoo Res-UNet models for 4-class (water, whitewater, sediment and other) segmentation of Sentinel-2 and Landsat-7/8 7-band (RGB+NIR+SWIR+NDWI+MNDWI) images of coasts. [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7358284
* segmentation zoo model name: `sat_7band_4class_7358284`

Training curve for the best model: 
![](https://zenodo.org/record/7358284/files/sat4class_7d_512_v1_trainhist_32.png)

Some example validation outputs:

![sat4class_7d_512_v1_val_635](https://user-images.githubusercontent.com/3596509/221052544-52e36304-0098-4005-9c32-f214f80da35a.png)
![sat4class_7d_512_v1_val_636](https://user-images.githubusercontent.com/3596509/221052546-fd12cf97-e7f8-45b9-a8ed-8a50a40131bd.png)
![sat4class_7d_512_v1_val_637](https://user-images.githubusercontent.com/3596509/221052549-20e8bac1-0a71-4da5-8c4c-fce1ad12f504.png)
![sat4class_7d_512_v1_val_638](https://user-images.githubusercontent.com/3596509/221052550-9cbd44db-3597-4403-8158-a38e6fed73ab.png)
![sat4class_7d_512_v1_val_639](https://user-images.githubusercontent.com/3596509/221052552-d35f9045-7cbd-4ab6-92a7-8ef7fa20eea4.png)


## Model for 512x512 NDWI imagery
* Zenodo release: https://zenodo.org/record/7352859
* model citation: Buscombe, Daniel. (2022). Doodleverse/Segmentation Zoo Res-UNet models for 4-class (water, whitewater, sediment and other) segmentation of Sentinel-2 and Landsat-7/8 1-band NDWI images of coasts. (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7352859
* segmentation zoo model name: `sat_NDWI_4class_7352859`

Training curve for the best model: 
![](https://zenodo.org/record/7352859/files/sat4class_ndwi_512_v1_trainhist_32.png)


Some example validation outputs:

![sat4class_ndwi_512_v1_val_635](https://user-images.githubusercontent.com/3596509/221052615-2a2f746f-94ab-4025-91c7-b67e2fac42a9.png)
![sat4class_ndwi_512_v1_val_636](https://user-images.githubusercontent.com/3596509/221052621-b527964b-0b9f-4846-bf65-5b6ee8f8536b.png)
![sat4class_ndwi_512_v1_val_637](https://user-images.githubusercontent.com/3596509/221052623-20eb67e0-4c8c-497c-8eeb-b8299ef789c3.png)
![sat4class_ndwi_512_v1_val_638](https://user-images.githubusercontent.com/3596509/221052626-dc99d17a-154b-4616-a137-14b46fd1534c.png)
![sat4class_ndwi_512_v1_val_639](https://user-images.githubusercontent.com/3596509/221052628-a3815e2a-449a-42d9-8558-3cdb01539151.png)


## Model for 512x512 MNDWI imagery
* Zenodo release: https://zenodo.org/record/7352850
* model citation: Buscombe, Daniel. (2022). Doodleverse/Segmentation Zoo Res-UNet models for 4-class (water, whitewater, sediment and other) segmentation of Sentinel-2 and Landsat-7/8 1-band MNDWI images of coasts. (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7352850
* segmentation zoo model name: `sat_MNDWI_4class_7352850`

Training curve for the best model: 

![sat4class_mndwi_512_v1_trainhist_32](https://user-images.githubusercontent.com/3596509/221052720-2b7d9307-5d5c-412c-a287-1c6aac691c20.png)

Some example validation outputs:

![sat4class_mndwi_512_v1_val_635](https://user-images.githubusercontent.com/3596509/221052766-327d068e-bae5-4015-9f79-816d32af6a72.png)
![sat4class_mndwi_512_v1_val_636](https://user-images.githubusercontent.com/3596509/221052768-d06b7e04-fdca-44f1-9c35-b43532137e06.png)
![sat4class_mndwi_512_v1_val_637](https://user-images.githubusercontent.com/3596509/221052771-5ada7521-ac6c-4049-aa3e-c1043523ee76.png)
![sat4class_mndwi_512_v1_val_638](https://user-images.githubusercontent.com/3596509/221052773-3fa38baf-26aa-4e2e-a6e5-d57af8e3d944.png)
![sat4class_mndwi_512_v1_val_639](https://user-images.githubusercontent.com/3596509/221052774-7604798f-00c4-41d1-985c-bb1f0fe0d515.png)
