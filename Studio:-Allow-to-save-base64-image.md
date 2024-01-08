Studio uses tinyMCE 5.5 for html editor. This editor automatically converts (messes up) base64 image to blob. To prevent this behavior, add the following config to tinyMCE config: 
```javascript
const config = {
   images_dataimg_filter: (img) => {
      return !img.src || !img.src.trim().startsWith('data:')
   },
}
```

---

**According to [tinyMCE](https://www.tiny.cloud/docs/configure/file-image-upload/#images_dataimg_filter): **

**Important:** This option was deprecated with the release of TinyMCE 5.3.  
images_dataimg_filter will be removed in TinyMCE 6.0.  

The `images_dataimg_filter` option is used to filter `<img>` elements before they are passed to [image_upload_handler](https://www.tiny.cloud/docs/configure/file-image-upload/#images_upload_handler) or [images_upload_url](https://www.tiny.cloud/docs/configure/file-image-upload/#images_upload_url). If the callback function provided returns `false` for an image, the image will not be uploaded.  

**Note:** The `images_dataimg_filter` option can also be used to specify a filter predicate function for disabling the logic that converts base64 images into blobs while within the editor. Tiny discourages using `images_dataimg_filter` for this purpose.