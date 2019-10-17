- Root images
  - Images located in the root of the `_source/_img` directory will be minimized and moved into your theme's `img` folder.
  - A `.webp` variant of each image will be created and placed alongside the original.
- Resized Images
  - In `package.json`, in the `imageResize` object, you can define a set of widths to resize an image to. All images in the folder indicated will be resized to each size.
    - All resizes will be based on the image‘s aspect ratio.
    - A `.webp` variant of each resize will be created.
    - For example, to resize all of the images in `_source/_img/resized` to the widths, 500, 1024, and 2048, use the following configuration:
      ```json
      {
        "imageResize": {
          "resized": {
            "sizes": [
              500,
              1024,
              2048
            ]
          }
        }
       }
      ```