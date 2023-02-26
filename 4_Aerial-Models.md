
<!-- ## :eight_spoked_asterisk: Models -->

# :floppy_disk: FloodNet

* FloodNet is a dataset of very high resolution (cm) Uncrewed Aerial Vehicle (UAV) imagery, labeled according to the following classes:
1. Background
2. Building-flooded
3. Building-non-flooded
4. Road-flooded
5. Road-non-flooded
6. Water
7. Tree
8. Vehicle
9. Pool
10. Grass

* [FloodNet dataset](https://github.com/BinaLab/FloodNet-Challenge-EARTHVISION2021)
* [challenge](http://www.classic.grss-ieee.org/earthvision2021/challenge.html)
* [paper](https://arxiv.org/abs/2012.02951)

## Example labeled imagery

![6287_overlay](https://user-images.githubusercontent.com/3596509/217070936-bb85efe4-efd0-4190-8dd8-4a5d0f5d94c5.png)
![6411_overlay](https://user-images.githubusercontent.com/3596509/217070947-2b99811e-3808-4ce0-989f-5c3b0a9d8367.png)
![6466_overlay](https://user-images.githubusercontent.com/3596509/217070960-aba84ae1-3240-4eb9-a8cb-98e78920a81a.png)

## Model for 768x512 imagery
* Zenodo release: https://zenodo.org/record/7566810#.Y-FljxzMLRY
* Buscombe, Daniel. (2023). Doodleverse/Segmentation Zoo/Seg2Map Res-UNet models for FloodNet/10-class segmentation of RGB 768x512 UAV images (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7566810
* segmentation zoo model name: `floodnet_10class_7566810`

Training curve for the best model: 

![floodnet_resunet_v13_trainhist_24](https://user-images.githubusercontent.com/3596509/217071130-6b7cbd3c-3896-437f-ab0d-76dc67ff87c4.png)

Some example validation outputs:
![floodnet_resunet_v13_val_356](https://user-images.githubusercontent.com/3596509/217071627-f29c2d7d-1aee-458a-866a-80e7571850a4.png)
![floodnet_resunet_v13_val_424](https://user-images.githubusercontent.com/3596509/217071714-435d96ab-9517-4ab2-81df-ca54a8a20369.png)
![floodnet_resunet_v13_val_469](https://user-images.githubusercontent.com/3596509/217071718-b3211dff-0996-465f-8df1-06adce574d21.png)


## Model for 1024x768 imagery
* Zenodo release: https://zenodo.org/record/7566797#.Y-FlkRzMLRY
* Buscombe, Daniel. (2023). Doodleverse/Segmentation Zoo/Seg2Map Res-UNet models for FloodNet/10-class segmentation of RGB 1024x768 UAV images (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7566797
* segmentation zoo model name: `floodnet_10class_7566797`

Training curve for the best model:
![floodnet_resunet_v4_trainhist_8](https://user-images.githubusercontent.com/3596509/217072040-570635f4-cde4-493c-b4a9-64e1fbdbda44.png)

Some example validation outputs:
![floodnet_resunet_v4_val_14](https://user-images.githubusercontent.com/3596509/217072294-73815123-49d1-483f-a813-a6b60cc70846.png)
![floodnet_resunet_v4_val_114](https://user-images.githubusercontent.com/3596509/217072298-0f8e964e-a574-4f14-b8db-7fd0a6c6475f.png)
![floodnet_resunet_v4_val_128](https://user-images.githubusercontent.com/3596509/217072302-ecd6d082-0594-43c7-b5d9-0f881db3c2ae.png)


# :floppy_disk: NOAA-ERI

* NOAA-ERI is a dataset of high resolution (cm - m) oblique aerial imagery, labeled according to the following classes:
1. Water
2. Sediment
3. Vegetation
4. Development

* [NOAA dataset](https://doi.org/10.5281/zenodo.7268083)
* Goldstein, Evan B., Buscombe, Daniel, Budavi, Priyanka, Favela, Jaycee, Fitzpatrick, Sharon, Gabbula, Sai Ram Ajay Krishna, Ku, Venus, Lazarus, Eli D., McCune, Ryan, Shah, Manish, Sigdel, Rajesh, & Tagner, Steven. (2022). Segmentation Labels for Emergency Response Imagery from Hurricane Barry, Delta, Dorian, Florence, Isaias, Laura, Michael, Sally, Zeta, and Tropical Storm Gordon (Version v1) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7268083

## Example labeled imagery

![C20060160-0_L14_overlay](https://user-images.githubusercontent.com/3596509/221378582-19c5077c-a68e-4a95-ac2e-f622e2fba3bc.png)
![C21771409-0_L7_overlay](https://user-images.githubusercontent.com/3596509/221378590-e9636ac7-e47c-45e9-a60a-a4029a1ad8b4.png)
![P26058502-1_L4_overlay](https://user-images.githubusercontent.com/3596509/221378639-b7f27567-8e0e-40a4-a477-c96c8477c1cb.png)
![P26058502-2_L4_overlay](https://user-images.githubusercontent.com/3596509/221378641-8c0f86d9-9110-4f4d-b5e2-7cee68ebd5f1.png)
![P26058502-3_L4_overlay](https://user-images.githubusercontent.com/3596509/221378644-7235ee3c-2469-4e89-95e2-8f5805c7b664.png)
![P26058556-0_L1_overlay](https://user-images.githubusercontent.com/3596509/221378647-d514e98e-be7d-4c72-a128-70d50189d9ce.png)
![P26058556-0_L4_overlay](https://user-images.githubusercontent.com/3596509/221378649-1f6a1455-6e21-4c7e-b2c1-e366ebccd293.png)


## Model for 768x512 imagery
* Zenodo release: https://zenodo.org/record/7631354#.Y_fWsIDMLRY
* Goldstein, Evan B. (2023). Doodleverse/Segmentation Zoo Res-UNet model for NOAA ERI/4-class segmentation of RGB 512x512 images (1.1) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7631354
* segmentation zoo model name: `noaa_4class_7631354`

Training curve for the best model: 

![](https://zenodo.org/record/7631354/files/NOAA_Feb_23_small_trainhist_8.png?download=1)



# :floppy_disk: Watermasking

* A dataset of high resolution (cm - m) oblique aerial imagery, labeled according to the following classes:
1. Water
2. Other

* [dataset](https://doi.org/10.5281/zenodo.7268082)
* dataset citation: Goldstein, Evan B., Buscombe, Daniel, Budavi, Priyanka, Favela, Jaycee, Fitzpatrick, Sharon, Gabbula, Sai Ram Ajay Krishna, Ku, Venus, Lazarus, Eli D., McCune, Ryan, Shah, Manish, Sigdel, Rajesh, & Tagner, Steven. (2022). Segmentation Labels for Emergency Response Imagery from Hurricane Barry, Delta, Dorian, Florence, Isaias, Laura, Michael, Sally, Zeta, and Tropical Storm Gordon (Version v1) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.726808

## Example labeled imagery


## Model for 1024x768 NOAA ERI imagery
* Zenodo release: https://zenodo.org/record/7604083#.Y_rrpIDMLRY
* model citation: Buscombe, Daniel. (2023). Doodleverse/Segmentation Zoo Res-UNet models for Aerial/NOAA ERI/2-class (water, nowater) segmentation of RGB 1024x768 high-res. images (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7604083
* segmentation zoo model name: `noaa_2class_7604083`

Training curve for the best model: 

![](https://zenodo.org/record/7604083/files/watermask_noaa_1024_768_v1_trainhist_24.png?download=1)

Some example validation outputs:


