`Telegram` compresses images to the representations that fit into the following boxes:
- `90x90`
- `320x320`
- `800x800`
- `1280x1280` (mobile)
- `2560x2560` (desktop)

The two last representations are used to display images on mobile and desktop apps respectively. Naively, we would want to upload the images in `2560` format and let telegram downscale it to `1280` for mobile devices. However, it was discovered that Telegram's compression works awfully with some images. Here is an example of the [image](https://twitter.com/rockset123321/status/1610022466050555906) (:warning: suggestive, possibly NSFW content) uploaded with `1200x1600` dimensions vs `900x1200` dimensions. This is what the difference is on Android:

| Originally uploaded `1200x1600` (Android view) | Originally uploaded `900x1200` (Android view)
|-|-
| ![image](https://user-images.githubusercontent.com/36276403/210460657-2809bc55-8deb-4be3-b186-c4bf5ccca980.png) | ![image](https://user-images.githubusercontent.com/36276403/210460753-56def500-dabb-4d9e-9482-31f4b38d8063.png)

You can see the work of the compression that *Telegram applies server side* to the left, whereas the image to the right was not changed by Telegram, because it already fits into `1280` bounding box for mobile. The quality difference tells for itself.

However, if these images are viewed via a desktop app, then the image to the left is displayed using its full `1200x1600` form, thus its quality is much better.

| Originally uploaded `1200x1600` (Desktop view) | Originally uploaded `900x1200` (Desktop view)
|-|-
| ![image](https://user-images.githubusercontent.com/36276403/210461157-289c8b96-0769-45d3-ae8d-55c978175031.png) | ![image](https://user-images.githubusercontent.com/36276403/210461192-b3aac287-2ec1-4ade-8571-021615b2be72.png)

Here are the sources of the images used for comparison:
- [`900x1200`](https://pbs.twimg.com/media/Flfy3yZXgAMzwcy?format=jpg&name=medium)
- [`1200x1600`](https://pbs.twimg.com/media/Flfy3yZXgAMzwcy?format=jpg&name=large)
