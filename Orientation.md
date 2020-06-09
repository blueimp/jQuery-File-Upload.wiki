A list of useful [[Options]] for image orientation:


1. To upload the original images, use the following [options](https://github.com/blueimp/jQuery-File-Upload/wiki/Options):
    ```js
    {
      imageOrientation: false,
      disableImageResize: true
    }
    ```
2. To upload images resized and reoriented on client-side and otherwise meta data preserved, use the following [options](https://github.com/blueimp/jQuery-File-Upload/wiki/Options):
    ```js
    {
      imageOrientation: true,
      disableImageResize: false
    }
    ```
3. To upload images with their original dimensions, their orientation corrected on client-side but otherwise metadata preserved, use the following [options](https://github.com/blueimp/jQuery-File-Upload/wiki/Options):
    ```js
    {
      imageOrientation: true,
      disableImageResize: false,
      imageMaxWidth: null,
      imageMaxHeight: null,
      imageForceResize: true
    }
    ```
4. To upload images resized on client-side, with their original pixel data orientation and meta data preserved, use the following [options](https://github.com/blueimp/jQuery-File-Upload/wiki/Options):
    ```js
    {
      disableExif: true,
      imageOrientation: 1,
      disableImageResize: false
    }
    ```
5. To upload images resized and reoriented on client-side and meta data discarded, use the following [options](https://github.com/blueimp/jQuery-File-Upload/wiki/Options):
    ```js
    {
      disableImageMetaDataSave: true,
      imageOrientation: true,
      disableImageResize: false
    }
    ```