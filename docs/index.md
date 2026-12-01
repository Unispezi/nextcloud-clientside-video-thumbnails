# Clientside Video Thumbnails for Nextcloud

[Deutsch](de/index.md)

Video previews for Nextcloud instances that can't run FFmpeg, such as managed hosting like Hetzner Storage Share. Your browser renders them.

![Files in grid view: video previews rendered by the browser](img/screenshot.png)

## How it works

1. You open a folder with videos in Files.
2. For each video without a preview, your browser loads a small part of it, grabs one frame and shows it right away.
3. It uploads the frame. From then on Nextcloud serves it as a normal preview: in Files, Photos, shares and the mobile apps.

The frame is the same one Nextcloud itself would take: at 5 seconds, or at 1 second for shorter videos.

**All at once:** under **Personal settings → Clientside Video Thumbnails**, **Create missing thumbnails** renders every video of yours without a preview in one go. See [For users](user.md).

## Help

- [For users](user.md): settings, creating all missing thumbnails at once, mobile data and battery.
- [For admins](admin.md): installing, what the server stores, deleting all thumbnails.

## Limits

**Web browser only.** Thumbnails are created by Nextcloud in a web browser, on the desktop or on the phone. The native Nextcloud apps, at least the one for Android, don't run the app's code: they create no thumbnails, but show the ones the browser made. On a phone, open your Nextcloud in Chrome, Safari or Firefox instead of the app.

**Videos the browser can't play.** Your browser can only render videos it can play. Depending on browser and device, HEVC (H.265), MKV or AVI files may stay without a preview. Another browser may manage them: Safari plays HEVC, for example.

## Thanks

This app stands on the shoulders of others. Many thanks to **Vinzenz Hersche** for [localthumbs](https://github.com/hersche/nc-local-thumbnailer), the idea of serving thumbnails made elsewhere as Nextcloud previews, and to **silversong88** for [Video Thumbnail Relay](https://github.com/silversong88/video_thumbs_relay), which this app is forked from.

## Links

- [Source code and issues](https://github.com/Unispezi/nextcloud-clientside-video-thumbnails)
- [Changelog](https://github.com/Unispezi/nextcloud-clientside-video-thumbnails/blob/main/CHANGELOG.md)
