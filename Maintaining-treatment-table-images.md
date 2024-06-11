For an overall example of this process see [Meloxicam](#meloxicam)

## Modifying a existing drug image
1. Locate the image folder associated with the drug and enter it. See [Locating the folder associated with a drug](#locating-the-folder-associated-with-a-drug) for steps on locating the folder associated with the drug.
   - If the folder does not exist, then the images do not exist, if they should, follow the steps in [creating new images for a drug](#creating-new-images-for-a-drug) and stop here.
2. If you are using the Github website, download the image. See [downloading a file from github](https://github.com/liamrdean/Karen-Formulary-Application/wiki/Managing-files-on-Github.com-with-a-GUI#downloading-a-file-from-github) for more information
3. Make you modifications to the image locally using a image editor
4. Upload the image to the same place on Github. See [uploading a file](https://github.com/liamrdean/Karen-Formulary-Application/wiki/Managing-files-on-Github.com-with-a-GUI#uploading-a-file) for information.
5. The image should now be changed.

## Creating new images for a drug
1. Take screenshot(s) of the pdf
2. Perform any image editing that is desired. We recommend cropping down to just outside the contents of the image.
3. If the image is not int the png format, convert it to the png format. Most image editors support exporting to png.
4. Rename the images following the format "N.png" where N is a number, the N determines which images are loaded first
   - For example with 1.png, 3.png and 2.png, the app will display 1.png 2.png and 3.png in that order.
5. Locate the image folder associated with the drug. See [Locating the folder associated with a drug](#locating-the-folder-associated-with-a-drug) for steps on locating the folder associated with the drug.
6. Move the images into the image folder associated with the drug.
7. Done, the image(s) you added should be in the folder you gave them.

For an overall example of this image creation process see [Meloxicam](#image-creation-for-meloxicam)

## Locating the folder associated with a drug
For this we using '/' to indicate a folder, for example in "abc/123/xyz", the file (or folder) "xyz" is in the folder "123" which is in the folder "abc".

You could simply search the drugs name in your file manager of choice, but that won't always work, so we recommend becoming doing the following steps instead to make this process easy.

1. Go to the root of this repository (the folder that you start in in this repository),similarly if you have cloned the repository to a local folder, the folder that was created by the git clone command is the root of your local version of this repository.

2. The image folder for a specific drug will be named `IMAGE_FOLDER` where `IMAGE_FOLDER` is determined by the following steps:
   NOTE: (This substitution is internal, meaning it only applies to the resources for the app, the drug can be named normally in the database and the app will resolve this with no problems)
   1. `IMAGE_FOLDER` must be the completely capitalized version of the name of the drug, this means "Meloxicam" would become "MELOXICAM"
   2. Any of the following characters `\\/:*?\"<>|` in `IMAGE_FOLDER` ***must be individually replaced*** with an underscore '\_'. 
      - This means that "ABC:123<XYZ\>?" would become "ABC\_123\_XYZ\_\_", note how the ">?" becomes two underscores, one per character
   3. Any instance of this exact string `./` needs to be replaced by `\_/`. This means that "ABC./XYZ" would become "ABC_/XYZ" but "AB.C/XYZ" would still be "AB.C/XYZ"

3. Now go to the Drug_Images folder. All drug image folders are located in "[app/src/main/assets/Drug_Images](https://github.com/liamrdean/Karen-Formulary-Application/tree/main/app/src/main/assets/Drug_Images)" relative to the root of this github repository (and your local clone of this repository if you have one).

4. If `app/src/main/assets/Drug_Images/IMAGE_FOLDER` (with `IMAGE_FOLDER` being the one created in step 2) does not exist, create it; ***make sure that it is valid according to step 2***

5. You now have the drug image folder for the specific drug.

For a simple example see [Meloxicam](#image-creation-for-meloxicam), and for a more complex one that requires path substitution see [Chloropheniramine - IV/IM](#chloropheniramine---ivim)



# Examples


## Chloropheniramine - IV/IM
This is an example of locating the image folder for a drug which requires substitution.

1. Move to the root of the repository
2. `IMAGE_FOLDER = "Chloropheniramine - IV/IM"`
   1. `IMAGE_FOLDER = "CHLOROPHENIRAMINE - IV/IM"`
   2. `IMAGE_FOLDER = "CHLOROPHENIRAMINE - IV_IM"`
   3. No occurence of `./` so there is no change
4. "app/src/main/assets/Drug_Images/`IMAGE_FOLDER`" is "app/src/main/assets/Drug_Images/CHLOROPHENIRAMINE - IV_IM"

Now we know that the image folder associated with Chloropheniramine - IV/IM is at `app/src/main/assets/Drug_Images/CHLOROPHENIRAMINE - IV_IM`


## Meloxicam
### Image creation for Meloxicam

Meloxicam is split on pages 90 and 91 in the pdf like so:

![meloxicam_full](https://github.com/liamrdean/Karen-Formulary-Application/assets/102832394/a507a9a3-86ff-4101-ad20-9274def8fb88)

From this we created 2 screenshots, A.jpeg and B.jpeg. We then skip ahead to step 3, where we now have cropped images named A.png and B.png.

A.png:

![A](https://github.com/liamrdean/Karen-Formulary-Application/assets/102832394/67d92723-4ae1-4fe8-a8cd-c2b23ad61cd9)

B.png:

![B](https://github.com/liamrdean/Karen-Formulary-Application/assets/102832394/81deda91-2e59-4d2d-b5cc-aad4d9a16b24)

A.png should occur first followed by B.png, so we renamed A.png to 1.png and B.png to 2.png

We are now at step 5 and need to locate the image folder for Meloxicam

### Locating the image folder for Meloxicam
We have the drug Meloxicam, so  and move on to the sub-steps of 2, we start with `IMAGE_FOLDER = "Meloxicam"`

i. `IMAGE_FOLDER = "MELOXICAM"`

ii. No occurences of `\\/:*?\"<>|` so there is no change

iii. No occurence of `./` so there is no change

Step 2 is over, resulting with `IMAGE_FOLDER = "MELOXICAM"`, this means "app/src/main/assets/Drug_Images/`IMAGE_FOLDER`" is "app/src/main/assets/Drug_Images/MELOXICAM"

We now know the image folder for Meloxicam is at `app/src/main/assets/Drug_Images/MELOXICAM`


### Adding the images into the Meloxicam folder
Navigate into `app/src/main/assets/Drug_Images/MELOXICAM` and follow the [file upload guide](https://github.com/liamrdean/Karen-Formulary-Application/wiki/Managing-files-on-Github.com-with-a-GUI#uploading-a-file) to upload 1.png and 2.png




