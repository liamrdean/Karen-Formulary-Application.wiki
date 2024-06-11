For an overall example see [Meloxicam](#meloxicam)


## Creating the new images for the drug
1. Take screenshot(s) of the pdf
2. Perform any image editing that is desired. We recommend cropping down to just outside the contents of the image.
3. If the image is not int the png format, convert it to the png format. Most image editors support exporting to png.
4. Rename the images following the format "N.png" where N is a number, the N determines which images are loaded first
   - For example with 1.png, 3.png and 2.png, the app will display 1.png 2.png and 3.png in that order.
5. Locate the image folder associated with the drug. See [Path to the images](#path-to-the-images) for steps on locating the folder associated with the drug.
6. Move the images into the folder associated with the drug.

## Locating the folder associated with a drug
For this we using '/' to indicate a folder, for example in "abc/123/xyz", the file or folder "xyz" is in the folder "123" which is in the folder "abc".

1. Go to the root of this repository (the folder that you start in in this repository),similarly if you have cloned the repository to a local folder, the folder that was created by the git clone command is the root of your local version of this repository.

2. The image folder for a specific drug will be named "IMAGE_FOLDER" where IMAGE_FOLDER is determined by the following steps:
   NOTE: (This substitution is internal, meaning it only applies to the resources for the app, the drug can be named normally in the database and the app will resolve this with no problems)
   1. IMAGE_FOLDER must be completely capitalized, this means "aBcdeF0123" would become "ABCDEF0123"
   2. Any of the following characters \\/:*?\"<>| in IMAGE_FOLDER ***must be individually replaced*** with an underscore '\_'. 
      - This means that "ABC:123<XYZ\>?" would become "ABC\_123\_XYZ\_\_", note how the ">?" becomes two underscores, one per character
   3. Any instance of this exact string "./" needs to be replaced by "\_/". This means that "abc./xyz" would become "abc_/xyz" but "ab.c/xyz" would still be "ab.c/xyz"
3. Now go to the Drug_Images folder. All drug image folders are located in "[app/src/main/assets/Drug_Images](https://github.com/liamrdean/Karen-Formulary-Application/tree/main/app/src/main/assets/Drug_Images)" relative to the root of this github repository.
4. If .../Drug_Images/IMAGE_FOLDER (with IMAGE_FOLDER being the one created in step 2) does, not exist, create it; ***make sure that it is valid according to step 2***
5. You now have the drug image folder for the specific drug.

For a simple example see [Meloxicam](#image-creation-for-meloxicam), and for a more complex one that requires path substitution, see (Image folder location example: Chloropheniramine - IV/IM)[#image-folder-location-examplez:-chloropheniramine---IV-IM]


2. The folder for a specific drug will be at app/src/main/assets/Drug_Images/"DRUG_NAME" where DRUG_NAME will be replaced by the name of the drug that has been modified to meet the following requirements 

We have provided 2 examples, LINK:MELOXICAM and LINK:CHLOROPHENIRAMINE - IV/IM since one is straight forward and the other requires a bit of work. We suggest reading both of them to understand the differences between locating the image folders for a drug which needs no path modification, and one that does.



# Examples


### Image creation example: Adrenaline
### Image folder location example: CHLOROPHENIRAMINE - IV/IM


## Overall example: Meloxicam
### Image creation for Meloxicam
### Locating the image folder for Meloxicam




