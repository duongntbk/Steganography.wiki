# Index
* [Usage](https://github.com/duongntbk/Steganography/wiki#usage)
  * [Initialize](https://github.com/duongntbk/Steganography/wiki#initialize)
  * [Hide data into picture](https://github.com/duongntbk/Steganography/wiki#hide-data-into-picture)
  * [Retrieve data from picture](https://github.com/duongntbk/Steganography/wiki#retrieve-data-from-picture)
* [Demo application](https://github.com/duongntbk/Steganography/wiki#demo-application)
* [Further reading](https://github.com/duongntbk/Steganography/wiki#further-reading)

# Usage

## Initialize

Begin by importing Crypto and ImageManipulating module into your project:

```
using Steganography.Crypto;
using Steganography.ImageManipulating;
```

Create an object to perform encryption using AES:

`encryptor = new RijndaelExample();`

You can also choose to not encrypt your data (not recommended):

`encryptor = new NoEncrypt();`

Create an ImageManipulator object and pass the encryptor you've just created:

```
manipulator = new ImageManipulator
{
    Encryptor = encryptor,
    Hasher = new HashUtilities(),
    PictureEditor = new PictureEditor
    {
        PixelEditor = new PixelEditor(),
    }
};
```

## Hide data into picture

Use ImageManipulator object to hide data into picture. 

```
var pictureData = File.ReadAllBytes("C:\\Desktop\\testPicture.bmp");
var secretFileData = File.ReadAllBytes("C:\\Desktop\\evilPlan.docx");
var secretFileExtension = "docx";
var password = "letmein";
var outputFormat = "bmp";
var pictureWithData = manipulator.HideFileIntoMedium(
                          pictureData, secretFileData, secretFileExtension, password , outputFormat);
File.WriteAllBytes("C:\\Desktop\\steganography.bmp", pictureWithData);
```

Note: 
* Right now only pictures in BMP or PNG format are supported.
* If you choose AES encryption but don't provide a password, your data will be encrypted with an empty string as password.
* If you provide a wrong extension for secret file, your data can still be hidden, but when you try to extract that data, the extracted file will also have wrong extension.

## Retrieve data from picture

Use ImageManipulator object to retrieve data from picture.

```
var pictureWithData = File.ReadAllBytes("C:\\Desktop\\steganography.bmp");
var password = "letmein";
var secretFile = manipulator.GetFileFromMedium(pictureWithData, password);
var secretFileName = $"C:\\Desktop\\totallyNotAEvilPlan.{secretFile.Extension}";
File.WriteAllBytes(secretFileName, secretFile.Data);
```

Note: 
* If picture does not contain hidden file, or if your password is incorrect, an exception will be thrown.

# Demo application

You can find a demo application in DemoGUI folder.

![Demo Application](https://user-images.githubusercontent.com/6082312/50471202-f051ac80-09f6-11e9-8869-bdd7e23d01f0.JPG)

# Further reading
[What is Steganography](https://github.com/duongntbk/Steganography/wiki/What-is-Steganography)