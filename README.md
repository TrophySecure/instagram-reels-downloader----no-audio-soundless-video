[Instagram Reels Downloader    No Audio Soundless Video](https://apify.com/alpha-scraper/instagram-reels-downloader----no-audio-soundless-video?fpr=data)

# 🎥 Instagram Reels  Downloader -- No Audio / Soundless video — Apify Actor

Easily download and extract metadata from **Instagram videos & reels** using this Apify-style actor.

This actor tries a combined (video+audio) download first, falls back to separate video/audio streams, and can optionally merge. It supports running on Apify (uses `Actor.create_proxy_configuration`, `Actor.push_data`) or locally.

---

## 🧩Instagram Reels  Downloader -- Features

- ✅ Accepts one-or-many Instagram post/reel URLs (`startUrls`) from actor input.
- ✅ Downloads video-only + audio-only.
- ✅ Returns rich metadata: title, uploader, upload_date, duration, view_count (when available), thumbnail, chosen formats and direct download links.
- ✅ Supports Apify proxy / custom proxy configuration from the actor input.
- ✅ Pushes each result to the Apify dataset and writes a metadata JSON  when run locally.
- ✅ Safe filename generation and optional download mode (only extract links/metadata by default).

---

## 🌟 What This Actor Provides

This actor takes **one or multiple Instagram Reels URLs** and returns:

- 🎬 Direct **video download URL**
- 🔊 Direct **audio URL**
- 🖼️ Thumbnail images
- 🧾 Reel metadata (title, description, author, engagement stats)
- 📦 All available video & audio quality formats

⚠️ **No media files are downloaded** — only direct URLs and metadata are returned.

---

## 📤Instagram Reels  Downloader -- Output Overview

For each Instagram Reel URL, the actor generates **one structured output item** containing all extracted information.

Each result is pushed to:

- Apify Dataset
- JSON output (structured & ready for automation)

---

## 🧩Instagram Reels  Downloader -- Output Fields Explained

| Field | Description |
| --- | --- |
| `original_url` | The original Instagram Reel URL |
| `title` | Reel title (if available) |
| `author_username` | Instagram username of the Reel creator |
| `description` | Caption or description of the Reel |
| `likes` | Total likes (formatted: 1K, 1.2M, etc.) |
| `comments` | Total comment count |
| `upload_date` | Human-readable upload date |
| `duration` | Video duration in seconds |
| `thumbnail_urls` | List of available thumbnail image URLs |
| `video_url` | Best available direct video URL |
| `audio_url` | Best available direct audio URL |
| `all_video_formats` | All detected video qualities and formats |
| `all_audio_formats` | All detected audio qualities and formats |
| `feedback` | Status message confirming successful extraction |
| `error` *(optional)* | Error message if extraction fails |

---

## 📦 Video & Audio Format Objects

Each item inside `all_video_formats` or `all_audio_formats` contains:

| Field | Meaning |
| --- | --- |
| `format_id` | Unique format identifier |
| `ext` | File extension (mp4, m4a, etc.) |
| `width` | Video width |
| `height` | Video height |
| `vcodec` | Video codec |
| `acodec` | Audio codec |
| `format_note` | Quality label |
| `filesize` | Approximate file size |
| `url` | Direct downloadable URL |

---

- ✔️ You can submit **one or many URLs**
- ✔️ URLs can be processed in a single run

### input example (Multipale URL)

```
{
    
    "startUrls": [
        {
            "url": "https://www.instagram.com/reels/DQhN-bbCtfE/"
        },
        {
            "url": "https://www.instagram.com/reel/DM2j7QXs7Jq/"
        }
    ]
}
```

---

## 📦 Example output (But audio or video url are separate in the output)

```
[
  {
    "original_url": "https://www.instagram.com/reel/DM2j7QXs7Jq/",
    "title": "Video by 4k_archives",
    "author_username": "4K ARCHIVES",
    "description": "DM to buy 4K upload settings and tricks!\n.\nFollow me @4k_archives \nFollow me @4k_archives \n.\n#spiderman #andrewgarfield #marvel #mcu",
    "likes": "20.8K",
    "comments": "43",
    "upload_date": "August 02, 2025",
    "duration": 16.966,
    "resolution": "1080x1920",
    "thumbnail_urls": [
      "https://scontent-ord5-3.cdninstagram.com/v/t51.2885-15/526764708_18072764087097390_2508487990485874292_n.jpg?stp=dst-jpg_e35_p640x640_sh0.08_tt6&efg=eyJ2ZW5jb2RlX3RhZyI6ImltYWdlX3VybGdlbi4xMDgweDE5MjAuc2RyLmY4Mjc4Ny5kZWZhdWx0X2NvdmVyX2ZyYW1lLmMyIn0&_nc_ht=scontent-ord5-3.cdninstagram.com&_nc_cat=106&_nc_oc=Q6cZ2QGYp3_c6H0E_m1TNqan15d785n-TvtwQuTzAklgRY6qPhthiiMylbIdu84xXOapmEk&_nc_ohc=9QJDYr8dUmsQ7kNvwHfNEBR&_nc_gid=-jSJSb8Iica5q6HxrV0btA&edm=ANTKIIoBAAAA&ccb=7-5&oh=00_AfhXhyZxZrlU5IqMx-q-VwEF8z-d3G7nZG2Wtp5B9VgIOg&oe=69189943&_nc_sid=d885a2",
      "https://scontent-ord5-3.cdninstagram.com/v/t51.2885-15/526764708_18072764087097390_2508487990485874292_n.jpg?stp=dst-jpg_e35_p750x750_sh0.08_tt6&efg=eyJ2ZW5jb2RlX3RhZyI6ImltYWdlX3VybGdlbi4xMDgweDE5MjAuc2RyLmY4Mjc4Ny5kZWZhdWx0X2NvdmVyX2ZyYW1lLmMyIn0&_nc_ht=scontent-ord5-3.cdninstagram.com&_nc_cat=106&_nc_oc=Q6cZ2QGYp3_c6H0E_m1TNqan15d785n-TvtwQuTzAklgRY6qPhthiiMylbIdu84xXOapmEk&_nc_ohc=9QJDYr8dUmsQ7kNvwHfNEBR&_nc_gid=-jSJSb8Iica5q6HxrV0btA&edm=ANTKIIoBAAAA&ccb=7-5&oh=00_AfjgsLMDTzuEBtJ85Ugu4W3M9heKvgbaOlvKnDqM57naKw&oe=69189943&_nc_sid=d885a2",
      "https://scontent-ord5-3.cdninstagram.com/v/t51.2885-15/526764708_18072764087097390_2508487990485874292_n.jpg?stp=dst-jpg_e15_fr_p1080x1080_tt6&efg=eyJ2ZW5jb2RlX3RhZyI6ImltYWdlX3VybGdlbi4xMDgweDE5MjAuc2RyLmY4Mjc4Ny5kZWZhdWx0X2NvdmVyX2ZyYW1lLmMyIn0&_nc_ht=scontent-ord5-3.cdninstagram.com&_nc_cat=106&_nc_oc=Q6cZ2QGYp3_c6H0E_m1TNqan15d785n-TvtwQuTzAklgRY6qPhthiiMylbIdu84xXOapmEk&_nc_ohc=9QJDYr8dUmsQ7kNvwHfNEBR&_nc_gid=-jSJSb8Iica5q6HxrV0btA&edm=ANTKIIoBAAAA&ccb=7-5&oh=00_AfiyWON4XiD8LWOb8F3n3gdFLPFPojUFl7zj34DWrbeJMg&oe=69189943&_nc_sid=d885a2"
    ],

    "video_url": "https:/.........................", # No Audio / Soundless video
    "audio_url": "https://........................",

    "best_combined_format": null,
    "best_video_format": {
      "format_id": "dash-730047133247778v",
      "ext": "mp4",
      "height": 1920,
      "width": 1080,
      "filesize": null,
      "url": "https://scontent-ord5-2.cdninstagram.com/o1/v/t2/f2/m367/AQOxk2k7WKwJU-2Dvhn-Ic4YSJ2NTC8nte9OogxJj7hw8baVQE6z01V0Kp1laj4CmnNz3VbOxGbzS9FKvGym5SXfY7zbSSWrvmlTYnE.mp4?_nc_cat=103&_nc_sid=9ca052&_nc_ht=scontent-ord5-2.cdninstagram.com&_nc_ohc=QgOH75IT-WoQ7kNvwHGv3uW&efg=eyJ2ZW5jb2RlX3RhZyI6ImlnLXhwdmRzLmNsaXBzLmMyLUMzLmRhc2hfcjJldmV2cDktcjFnZW4ydnA5X3E5MCIsInZpZGVvX2lkIjpudWxsLCJvaWxfdXJsZ2VuX2FwcF9pZCI6OTM2NjE5NzQzMzkyNDU5LCJjbGllbnRfbmFtZSI6ImlnIiwieHB2X2Fzc2V0X2lkIjo3NTY5ODQxMzcwNDk2MjEsImFzc2V0X2FnZV9kYXlzIjoxMDAsInZpX3VzZWNhc2VfaWQiOjEwMDk5LCJkdXJhdGlvbl9zIjoxNiwiYml0cmF0ZSI6NTUzMjE4MiwidXJsZ2VuX3NvdXJjZSI6Ind3dyJ9&ccb=17-1&_nc_gid=-jSJSb8Iica5q6HxrV0btA&_nc_zt=28&oh=00_AfizfIhjsg6PBArnxMhS5gHsc4Tr1M9wGLHkLYFIZbYlTA&oe=69188934"
    },
    "best_audio_format": {
      "format_id": "dash-1285065823337296ad",
      "ext": "m4a",
      "abr": 66.692,
      "filesize": null,
      "url": "https://scontent-ord5-1.cdninstagram.com/o1/v/t16/f2/m69/AQPDaO0_QMQc_nQLwXgrm6OUnaErpnw5HDX_UeEqwqZeyx3XPas-u_-gxNsBK5a2lKRUkYUZMUDAJsdNs74MSeSJ.mp4?strext=1&_nc_cat=108&_nc_sid=9ca052&_nc_ht=scontent-ord5-1.cdninstagram.com&_nc_ohc=QLix_R87UpoQ7kNvwHxifDy&efg=eyJ2ZW5jb2RlX3RhZyI6ImlnLXhwdmRzLmNsaXBzLmMyLUMzLmRhc2hfbG5faGVhYWNfdmJyM19hdWRpbyIsInZpZGVvX2lkIjpudWxsLCJvaWxfdXJsZ2VuX2FwcF9pZCI6OTM2NjE5NzQzMzkyNDU5LCJjbGllbnRfbmFtZSI6ImlnIiwieHB2X2Fzc2V0X2lkIjo3NTY5ODQxMzcwNDk2MjEsImFzc2V0X2FnZV9kYXlzIjoxMDAsInZpX3VzZWNhc2VfaWQiOjEwMDk5LCJkdXJhdGlvbl9zIjoxNiwiYml0cmF0ZSI6NjcxNDUsInVybGdlbl9zb3VyY2UiOiJ3d3cifQ%3D%3D&ccb=17-1&_nc_gid=-jSJSb8Iica5q6HxrV0btA&_nc_zt=28&oh=00_AfgFqVzHP1hw_pUd4doi4Pv0y-eBT_zG1kb_rI5dGqt6gw&oe=691893D0"
    },
    "all_video_formats": [
      {
        "format_id": "dash-2962653290576151vd",
        "ext": "mp4",
        "height": 960,
        "width": 540,
        "vcodec": "vp09.00.30.08.00.01.01.01.00",
        "acodec": "none",
        "format_note": "DASH video",
        "url": "https://scontent-ord5-1.cdninstagram.com/o1/v/t2/f2/m367/AQNLfXqaUxrGGSKi9qxTJUENWGEwvJpOC4SKIvg2RgyFb9TU-TjXxaBGpYP_tyyOXWxOjCc8-Th5Dczg9DCNFH2JqHWre0lKARvNJvs.mp4?_nc_cat=101&_nc_sid=9ca052&_nc_ht=scontent-ord5-1.cdninstagram.com&_nc_ohc=fyNpl5DdPAgQ7kNvwGUGcA8&efg=eyJ2ZW5jb2RlX3RhZyI6ImlnLXhwdmRzLmNsaXBzLmMyLUMzLmRhc2hfcjJldmV2cDktcjFnZW4ydnA5X3EyMCIsInZpZGVvX2lkIjpudWxsLCJvaWxfdXJsZ2VuX2FwcF9pZCI6OTM2NjE5NzQzMzkyNDU5LCJjbGllbnRfbmFtZSI6ImlnIiwieHB2X2Fzc2V0X2lkIjo3NTY5ODQxMzcwNDk2MjEsImFzc2V0X2FnZV9kYXlzIjoxMDAsInZpX3VzZWNhc2VfaWQiOjEwMDk5LCJkdXJhdGlvbl9zIjoxNiwiYml0cmF0ZSI6MzI5MTA0LCJ1cmxnZW5fc291cmNlIjoid3d3In0%3D&ccb=17-1&_nc_gid=-jSJSb8Iica5q6HxrV0btA&_nc_zt=28&oh=00_AfgDltz5Enlz6mkrLX7v2dq2nzVNJy88Zqmf5UtWWLVngg&oe=6918BDD2",
        "filesize": 697947
      },
      {
        "format_id": "dash-1282367179904102v",
        "ext": "mp4",
        "height": 1280,
        "width": 720,
        "vcodec": "vp09.00.31.08.00.01.01.01.00",
        "acodec": "none",
        "format_note": "DASH video",
        "url": "https://scontent-ord5-2.cdninstagram.com/o1/v/t2/f2/m367/AQNdQW0lkglc12rgjIwSTYmInHZSaEGjflZmA47PV_QPJEVrhOAKPu1fe0P0kFXeFVnpDJ3uaOfQPQZud6Dl9NUti94S2UUmeyAsJPQ.mp4?_nc_cat=104&_nc_sid=9ca052&_nc_ht=scontent-ord5-2.cdninstagram.com&_nc_ohc=ho0LFUULwTwQ7kNvwHI-wkH&efg=eyJ2ZW5jb2RlX3RhZyI6ImlnLXhwdmRzLmNsaXBzLmMyLUMzLmRhc2hfcjJldmV2cDktcjFnZW4ydnA5X3EzMCIsInZpZGVvX2lkIjpudWxsLCJvaWxfdXJsZ2VuX2FwcF9pZCI6OTM2NjE5NzQzMzkyNDU5LCJjbGllbnRfbmFtZSI6ImlnIiwieHB2X2Fzc2V0X2lkIjo3NTY5ODQxMzcwNDk2MjEsImFzc2V0X2FnZV9kYXlzIjoxMDAsInZpX3VzZWNhc2VfaWQiOjEwMDk5LCJkdXJhdGlvbl9zIjoxNiwiYml0cmF0ZSI6NDYzODA0LCJ1cmxnZW5fc291cmNlIjoid3d3In0%3D&ccb=17-1&_nc_gid=-jSJSb8Iica5q6HxrV0btA&_nc_zt=28&oh=00_AfhTQK1xvWSekKhu1Nr8MeYbIcAiBMx-iXXcoBxh8l7UKA&oe=6918A545",
        "filesize": 983612
      },
      {
        "format_id": "dash-746532014636208v",
        "ext": "mp4",
        "height": 1280,
        "width": 720,
        "vcodec": "vp09.00.31.08.00.01.01.01.00",
        "acodec": "none",
        "format_note": "DASH video",
        "url": "https://scontent-ord5-2.cdninstagram.com/o1/v/t2/f2/m367/AQNkLIV-YWS6ttD-vwg4MqCDMbUfB01V4fCZm9EnkWs7OJOk_gNQfcwJSETXKl-fgZsUMqCVXd5WUMf3Wdzw5fTE_X7I6nj-OeXt194.mp4?_nc_cat=102&_nc_sid=9ca052&_nc_ht=scontent-ord5-2.cdninstagram.com&_nc_ohc=sIjDpTLgD2cQ7kNvwG__mAn&efg=eyJ2ZW5jb2RlX3RhZyI6ImlnLXhwdmRzLmNsaXBzLmMyLUMzLmRhc2hfcjJldmV2cDktcjFnZW4ydnA5X3E0MCIsInZpZGVvX2lkIjpudWxsLCJvaWxfdXJsZ2VuX2FwcF9pZCI6OTM2NjE5NzQzMzkyNDU5LCJjbGllbnRfbmFtZSI6ImlnIiwieHB2X2Fzc2V0X2lkIjo3NTY5ODQxMzcwNDk2MjEsImFzc2V0X2FnZV9kYXlzIjoxMDAsInZpX3VzZWNhc2VfaWQiOjEwMDk5LCJkdXJhdGlvbl9zIjoxNiwiYml0cmF0ZSI6NjY1NzAxLCJ1cmxnZW5fc291cmNlIjoid3d3In0%3D&ccb=17-1&_nc_gid=-jSJSb8Iica5q6HxrV0btA&_nc_zt=28&oh=00_AfiJNtzAzr351MdHt3IB4BQQ_9jU7lpMKr6QZed20X4GSQ&oe=6918ADB3",
        "filesize": 1411785
      },
      {
        "format_id": "dash-24346943964942275v",
        "ext": "mp4",
        "height": 1280,
        "width": 720,
        "vcodec": "vp09.00.31.08.00.01.01.01.00",
        "acodec": "none",
        "format_note": "DASH video",
        "url": "https://scontent-ord5-2.cdninstagram.com/o1/v/t2/f2/m367/AQPY9xyhuuhRK2jmfM9qF5ZZL69rA0hHgNtPX5DPJZjII4f-toW9p_IqMXy6tYYorOAW1lanoAaIx8q8PS4bjbHKCNRs7x9cGA3oP_Y.mp4?_nc_cat=103&_nc_sid=9ca052&_nc_ht=scontent-ord5-2.cdninstagram.com&_nc_ohc=u9JlthKwRvwQ7kNvwG0Jt6T&efg=eyJ2ZW5jb2RlX3RhZyI6ImlnLXhwdmRzLmNsaXBzLmMyLUMzLmRhc2hfcjJldmV2cDktcjFnZW4ydnA5X3E1MCIsInZpZGVvX2lkIjpudWxsLCJvaWxfdXJsZ2VuX2FwcF9pZCI6OTM2NjE5NzQzMzkyNDU5LCJjbGllbnRfbmFtZSI6ImlnIiwieHB2X2Fzc2V0X2lkIjo3NTY5ODQxMzcwNDk2MjEsImFzc2V0X2FnZV9kYXlzIjoxMDAsInZpX3VzZWNhc2VfaWQiOjEwMDk5LCJkdXJhdGlvbl9zIjoxNiwiYml0cmF0ZSI6OTUzOTg0LCJ1cmxnZW5fc291cmNlIjoid3d3In0%3D&ccb=17-1&_nc_gid=-jSJSb8Iica5q6HxrV0btA&_nc_zt=28&oh=00_AfjOH_-PJ1gqxNVbQZ3jhajLYAZWbEhYGBHT4zKuD2tSWQ&oe=6918BF70",
        "filesize": 2023161
      },
      {
        "format_id": "dash-949488457309317v",
        "ext": "mp4",
        "height": 1280,
        "width": 720,
        "vcodec": "vp09.00.31.08.00.01.01.01.00",
        "acodec": "none",
        "format_note": "DASH video",
        "url": "https://scontent-ord5-3.cdninstagram.com/o1/v/t2/f2/m367/AQOtAozwGJZLDzzY6ktatKfVVdCWQSZqgV1NA_vbCcMeJqBoOiy1HpmEYiWAgi9W-WXAAAVxA0vjNvOY7VmOxbSfCM0_9x8joi1bCHw.mp4?_nc_cat=106&_nc_sid=9ca052&_nc_ht=scontent-ord5-3.cdninstagram.com&_nc_ohc=YA_eO4EwR_kQ7kNvwHyEOY7&efg=eyJ2ZW5jb2RlX3RhZyI6ImlnLXhwdmRzLmNsaXBzLmMyLUMzLmRhc2hfcjJldmV2cDktcjFnZW4ydnA5X3E2MCIsInZpZGVvX2lkIjpudWxsLCJvaWxfdXJsZ2VuX2FwcF9pZCI6OTM2NjE5NzQzMzkyNDU5LCJjbGllbnRfbmFtZSI6ImlnIiwieHB2X2Fzc2V0X2lkIjo3NTY5ODQxMzcwNDk2MjEsImFzc2V0X2FnZV9kYXlzIjoxMDAsInZpX3VzZWNhc2VfaWQiOjEwMDk5LCJkdXJhdGlvbl9zIjoxNiwiYml0cmF0ZSI6MTM4NDUxMSwidXJsZ2VuX3NvdXJjZSI6Ind3dyJ9&ccb=17-1&_nc_gid=-jSJSb8Iica5q6HxrV0btA&_nc_zt=28&oh=00_AfhUrprXdVOLj77ofIoBpqZXw06Y2nY9XVLoYbf1wjYvCg&oe=6918BF3B",
        "filesize": 2936201
      },
      {
        "format_id": "dash-753057757321332v",
        "ext": "mp4",
        "height": 1280,
        "width": 720,
        "vcodec": "vp09.00.31.08.00.01.01.01.00",
        "acodec": "none",
        "format_note": "DASH video",
        "url": "https://scontent-ord5-1.cdninstagram.com/o1/v/t2/f2/m367/AQNgK4R0eB_iH3HqIh9Dup_7K3FawrEYm4Y4GEZD_Oix4lzTjfw0i1NyaHsUqz25uCPGwWtGCUSGsXJGirj-INHamgfQbCadZ4LEEEk.mp4?_nc_cat=111&_nc_sid=9ca052&_nc_ht=scontent-ord5-1.cdninstagram.com&_nc_ohc=fO44rCQDHjAQ7kNvwF6zkIf&efg=eyJ2ZW5jb2RlX3RhZyI6ImlnLXhwdmRzLmNsaXBzLmMyLUMzLmRhc2hfcjJldmV2cDktcjFnZW4ydnA5X3E3MCIsInZpZGVvX2lkIjpudWxsLCJvaWxfdXJsZ2VuX2FwcF9pZCI6OTM2NjE5NzQzMzkyNDU5LCJjbGllbnRfbmFtZSI6ImlnIiwieHB2X2Fzc2V0X2lkIjo3NTY5ODQxMzcwNDk2MjEsImFzc2V0X2FnZV9kYXlzIjoxMDAsInZpX3VzZWNhc2VfaWQiOjEwMDk5LCJkdXJhdGlvbl9zIjoxNiwiYml0cmF0ZSI6MTk4NTQ3NywidXJsZ2VuX3NvdXJjZSI6Ind3dyJ9&ccb=17-1&_nc_gid=-jSJSb8Iica5q6HxrV0btA&_nc_zt=28&oh=00_AfilGHmYPGemWfXj9xojpSfuuAmnCfipt7apwh2uErq6Bg&oe=6918B118",
        "filesize": 4210700
      },
      {
        "format_id": "dash-2158294271262592v",
        "ext": "mp4",
        "height": 1280,
        "width": 720,
        "vcodec": "vp09.00.31.08.00.01.01.01.00",
        "acodec": "none",
        "format_note": "DASH video",
        "url": "https://scontent-ord5-2.cdninstagram.com/o1/v/t2/f2/m367/AQMyiYXTXiHAA7ezSkdFYx5n4ap5in_LAcGl0xsWkK9NDPOKNr1cfva4YKC6PFbubRcwx3DTKb922XWuU5K73hzLIUrTUt3yW42YABs.mp4?_nc_cat=103&_nc_sid=9ca052&_nc_ht=scontent-ord5-2.cdninstagram.com&_nc_ohc=iiUUrOdsml4Q7kNvwFKQmWh&efg=eyJ2ZW5jb2RlX3RhZyI6ImlnLXhwdmRzLmNsaXBzLmMyLUMzLmRhc2hfcjJldmV2cDktcjFnZW4ydnA5X3E4MCIsInZpZGVvX2lkIjpudWxsLCJvaWxfdXJsZ2VuX2FwcF9pZCI6OTM2NjE5NzQzMzkyNDU5LCJjbGllbnRfbmFtZSI6ImlnIiwieHB2X2Fzc2V0X2lkIjo3NTY5ODQxMzcwNDk2MjEsImFzc2V0X2FnZV9kYXlzIjoxMDAsInZpX3VzZWNhc2VfaWQiOjEwMDk5LCJkdXJhdGlvbl9zIjoxNiwiYml0cmF0ZSI6MzI0ODg2NSwidXJsZ2VuX3NvdXJjZSI6Ind3dyJ9&ccb=17-1&_nc_gid=-jSJSb8Iica5q6HxrV0btA&_nc_zt=28&oh=00_Afi6Ef_GMiaZwVXSTAQ7QmkddLRZM2sCDuONda9ZM6VrlA&oe=69189B20",
        "filesize": 6890030
      },
      {
        "format_id": "8",
        "ext": "mp4",
        "height": 1920,
        "width": 1080,
        "vcodec": null,
        "acodec": null,
        "format_note": null,
        "url": "https://scontent-ord5-3.cdninstagram.com/o1/v/t2/f2/m86/AQNFEGwErG6EagnObiSIWURa1JYnQXbkZNIAj3A9K7f7rVIj6PFZlUSBbRfC45pmc3Wv7mUmTUJk2pV3a0fU_9STjeubS47bpO3gDwA.mp4?_nc_cat=109&_nc_sid=5e9851&_nc_ht=scontent-ord5-3.cdninstagram.com&_nc_ohc=kb-uMpCcmPAQ7kNvwFw08W4&efg=eyJ2ZW5jb2RlX3RhZyI6Inhwdl9wcm9ncmVzc2l2ZS5JTlNUQUdSQU0uQ0xJUFMuQzMuNzIwLmRhc2hfYmFzZWxpbmVfMV92MSIsInhwdl9hc3NldF9pZCI6NzU2OTg0MTM3MDQ5NjIxLCJhc3NldF9hZ2VfZGF5cyI6MTAwLCJ2aV91c2VjYXNlX2lkIjoxMDA5OSwiZHVyYXRpb25fcyI6MTYsInVybGdlbl9zb3VyY2UiOiJ3d3cifQ%3D%3D&ccb=17-1&vs=3691a460e81439cd&_nc_vs=HBksFQIYUmlnX3hwdl9yZWVsc19wZXJtYW5lbnRfc3JfcHJvZC8yNjQ5QTQ1QTlENzBERDI3RjMwMzEwN0E3OEEwOTM4OV92aWRlb19kYXNoaW5pdC5tcDQVAALIARIAFQIYOnBhc3N0aHJvdWdoX2V2ZXJzdG9yZS9HTWxQU2g4c1dvM1g2RFlFQUNUZzFiRHI2ME1mYnFfRUFBQUYVAgLIARIAKAAYABsCiAd1c2Vfb2lsATEScHJvZ3Jlc3NpdmVfcmVjaXBlATEVAAAmqpi3qaOe2AIVAigCQzMsF0Aw90vGp--eGBJkYXNoX2Jhc2VsaW5lXzFfdjERAHX-B2XmnQEA&_nc_gid=-jSJSb8Iica5q6HxrV0btA&_nc_zt=28&oh=00_Afi1L-Po7N4CHWmJ20pFf4PWak8nynHw7ZAPiCUSMz0Qvg&oe=6914B1D6",
        "filesize": null
      },
      {
        "format_id": "dash-730047133247778v",
        "ext": "mp4",
        "height": 1920,
        "width": 1080,
        "vcodec": "vp09.00.40.08.00.01.01.01.00",
        "acodec": "none",
        "format_note": "DASH video",
        "url": "https://scontent-ord5-2.cdninstagram.com/o1/v/t2/f2/m367/AQOxk2k7WKwJU-2Dvhn-Ic4YSJ2NTC8nte9OogxJj7hw8baVQE6z01V0Kp1laj4CmnNz3VbOxGbzS9FKvGym5SXfY7zbSSWrvmlTYnE.mp4?_nc_cat=103&_nc_sid=9ca052&_nc_ht=scontent-ord5-2.cdninstagram.com&_nc_ohc=QgOH75IT-WoQ7kNvwHGv3uW&efg=eyJ2ZW5jb2RlX3RhZyI6ImlnLXhwdmRzLmNsaXBzLmMyLUMzLmRhc2hfcjJldmV2cDktcjFnZW4ydnA5X3E5MCIsInZpZGVvX2lkIjpudWxsLCJvaWxfdXJsZ2VuX2FwcF9pZCI6OTM2NjE5NzQzMzkyNDU5LCJjbGllbnRfbmFtZSI6ImlnIiwieHB2X2Fzc2V0X2lkIjo3NTY5ODQxMzcwNDk2MjEsImFzc2V0X2FnZV9kYXlzIjoxMDAsInZpX3VzZWNhc2VfaWQiOjEwMDk5LCJkdXJhdGlvbl9zIjoxNiwiYml0cmF0ZSI6NTUzMjE4MiwidXJsZ2VuX3NvdXJjZSI6Ind3dyJ9&ccb=17-1&_nc_gid=-jSJSb8Iica5q6HxrV0btA&_nc_zt=28&oh=00_AfizfIhjsg6PBArnxMhS5gHsc4Tr1M9wGLHkLYFIZbYlTA&oe=69188934",
        "filesize": 11732374
      }
    ],
    "all_audio_formats": [
      {
        "format_id": "dash-1285065823337296ad",
        "ext": "m4a",
        "height": null,
        "width": null,
        "vcodec": "none",
        "acodec": "mp4a.40.5",
        "format_note": "DASH audio",
        "url": "https://scontent-ord5-1.cdninstagram.com/o1/v/t16/f2/m69/AQPDaO0_QMQc_nQLwXgrm6OUnaErpnw5HDX_UeEqwqZeyx3XPas-u_-gxNsBK5a2lKRUkYUZMUDAJsdNs74MSeSJ.mp4?strext=1&_nc_cat=108&_nc_sid=9ca052&_nc_ht=scontent-ord5-1.cdninstagram.com&_nc_ohc=QLix_R87UpoQ7kNvwHxifDy&efg=eyJ2ZW5jb2RlX3RhZyI6ImlnLXhwdmRzLmNsaXBzLmMyLUMzLmRhc2hfbG5faGVhYWNfdmJyM19hdWRpbyIsInZpZGVvX2lkIjpudWxsLCJvaWxfdXJsZ2VuX2FwcF9pZCI6OTM2NjE5NzQzMzkyNDU5LCJjbGllbnRfbmFtZSI6ImlnIiwieHB2X2Fzc2V0X2lkIjo3NTY5ODQxMzcwNDk2MjEsImFzc2V0X2FnZV9kYXlzIjoxMDAsInZpX3VzZWNhc2VfaWQiOjEwMDk5LCJkdXJhdGlvbl9zIjoxNiwiYml0cmF0ZSI6NjcxNDUsInVybGdlbl9zb3VyY2UiOiJ3d3cifQ%3D%3D&ccb=17-1&_nc_gid=-jSJSb8Iica5q6HxrV0btA&_nc_zt=28&oh=00_AfgFqVzHP1hw_pUd4doi4Pv0y-eBT_zG1kb_rI5dGqt6gw&oe=691893D0",
        "filesize": 141437
      }
    ],
    "feedback": "Scraped direct download URLs (no files downloaded)."
  },
  {
    "original_url": "https://www.instagram.com/reels/DQhN-bbCtfE/",
    "title": "Video by ege.fr",
    "author_username": "ege.fr",
    "description": "😍",
    "likes": "22.3K",
    "comments": "87",
    "upload_date": "November 01, 2025",
    "duration": 11.47,
    "resolution": "640x1136",
    "thumbnail_urls": [
      "https://instagram.fknu1-1.fna.fbcdn.net/v/t51.2885-15/573325183_1804599283517137_2729043521802603907_n.jpg?stp=dst-jpg_e15_tt6&efg=eyJ2ZW5jb2RlX3RhZyI6ImltYWdlX3VybGdlbi42NDB4MTEzNi5zZHIuZjcxODc4Lm5mcmFtZV9jb3Zlcl9mcmFtZS5jMiJ9&_nc_ht=instagram.fknu1-1.fna.fbcdn.net&_nc_cat=101&_nc_oc=Q6cZ2QH98eYdUt8RfTf_krJezhjSE-3K2znzodVF_f02spyFGSi8Jeq_VlFy5P9uc6oRGBI&_nc_ohc=VJw-ILCSHDQQ7kNvwGV5B8B&_nc_gid=3No8p28oz5V-IertxgVR6w&edm=ANTKIIoBAAAA&ccb=7-5&oh=00_AfhzIV7QwlkJvGmIKOi2uoM8FAbOo99ScwcLJDDZJg3F_g&oe=6918B9D5&_nc_sid=d885a2",
      "https://instagram.fknu1-1.fna.fbcdn.net/v/t51.2885-15/573325183_1804599283517137_2729043521802603907_n.jpg?stp=dst-jpg_e15_tt6&efg=eyJ2ZW5jb2RlX3RhZyI6ImltYWdlX3VybGdlbi42NDB4MTEzNi5zZHIuZjcxODc4Lm5mcmFtZV9jb3Zlcl9mcmFtZS5jMiJ9&_nc_ht=instagram.fknu1-1.fna.fbcdn.net&_nc_cat=101&_nc_oc=Q6cZ2QH98eYdUt8RfTf_krJezhjSE-3K2znzodVF_f02spyFGSi8Jeq_VlFy5P9uc6oRGBI&_nc_ohc=VJw-ILCSHDQQ7kNvwGV5B8B&_nc_gid=3No8p28oz5V-IertxgVR6w&edm=ANTKIIoBAAAA&ccb=7-5&oh=00_AfhzIV7QwlkJvGmIKOi2uoM8FAbOo99ScwcLJDDZJg3F_g&oe=6918B9D5&_nc_sid=d885a2",
      "https://instagram.fknu1-1.fna.fbcdn.net/v/t51.2885-15/573325183_1804599283517137_2729043521802603907_n.jpg?stp=dst-jpg_e15_tt6&efg=eyJ2ZW5jb2RlX3RhZyI6ImltYWdlX3VybGdlbi42NDB4MTEzNi5zZHIuZjcxODc4Lm5mcmFtZV9jb3Zlcl9mcmFtZS5jMiJ9&_nc_ht=instagram.fknu1-1.fna.fbcdn.net&_nc_cat=101&_nc_oc=Q6cZ2QH98eYdUt8RfTf_krJezhjSE-3K2znzodVF_f02spyFGSi8Jeq_VlFy5P9uc6oRGBI&_nc_ohc=VJw-ILCSHDQQ7kNvwGV5B8B&_nc_gid=3No8p28oz5V-IertxgVR6w&edm=ANTKIIoBAAAA&ccb=7-5&oh=00_AfhzIV7QwlkJvGmIKOi2uoM8FAbOo99ScwcLJDDZJg3F_g&oe=6918B9D5&_nc_sid=d885a2"
    ],

    "video_url": "https:/.........................", # No Audio / Soundless video
    "audio_url": "https://........................",
    
    "best_combined_format": null,
    "best_video_format": {
      "format_id": "dash-1860006881288604v",
      "ext": "mp4",
      "height": 1920,
      "width": 1080,
      "filesize": null,
      "url": "https://instagram.fknu1-4.fna.fbcdn.net/o1/v/t2/f2/m367/AQMjPpCTo_CpVcGToHUwWMbjqTCzY1DTIqG0-aDPqZBANJVHzIkyrdHQtCrC-wpLA9QWju5jly5BHYwph8Tabrd2RoiNWlj41tzuePM.mp4?_nc_cat=108&_nc_oc=AdmtKrz5tp-fekXycQOgJqK6M-utdWDsaEShTxu25g5ApWBrlZVAzFSmUf7zzRVTf1E&_nc_sid=9ca052&_nc_ht=instagram.fknu1-4.fna.fbcdn.net&_nc_ohc=1aXachW4B28Q7kNvwHglwQ_&efg=eyJ2ZW5jb2RlX3RhZyI6ImlnLXhwdmRzLmNsaXBzLmMyLUMzLmRhc2hfcjJldmV2cDktcjFnZW4ydnA5X3E5MCIsInZpZGVvX2lkIjpudWxsLCJvaWxfdXJsZ2VuX2FwcF9pZCI6OTM2NjE5NzQzMzkyNDU5LCJjbGllbnRfbmFtZSI6ImlnIiwieHB2X2Fzc2V0X2lkIjo3OTc5MDEwNjY1NTI2MzksImFzc2V0X2FnZV9kYXlzIjo5LCJ2aV91c2VjYXNlX2lkIjoxMDA5OSwiZHVyYXRpb25fcyI6MTEsImJpdHJhdGUiOjE2MTcxMDUsInVybGdlbl9zb3VyY2UiOiJ3d3cifQ%3D%3D&ccb=17-1&_nc_gid=3No8p28oz5V-IertxgVR6w&_nc_zt=28&oh=00_AfgbryacdruFXVINd209zo3Jrc2vzAvO6_hFAr2-85CE4w&oe=6918B1FD"
    },
    "best_audio_format": {
      "format_id": "dash-830694942654978ad",
      "ext": "m4a",
      "abr": 64.312,
      "filesize": null,
      "url": "https://instagram.fknu1-6.fna.fbcdn.net/o1/v/t16/f2/m69/AQP9WSVFrTNIYHgetH3TPQsPoOhjOpg8ugW7-Di6BijewHnR4dJbAF_jXxNOZtMEyOrou5L81KqUffQH0TS2hSOW.mp4?strext=1&_nc_cat=102&_nc_oc=AdkpCcbCFRoiW8yeFAY6PBOjw98Fo28Lmpv2rjzilwzjwsF_LFA3u-V3yTlTJwJzhS4&_nc_sid=9ca052&_nc_ht=instagram.fknu1-6.fna.fbcdn.net&_nc_ohc=RifpNYSadMIQ7kNvwHw-VPP&efg=eyJ2ZW5jb2RlX3RhZyI6ImlnLXhwdmRzLmNsaXBzLmMyLUMzLmRhc2hfbG5faGVhYWNfdmJyM19hdWRpbyIsInZpZGVvX2lkIjpudWxsLCJvaWxfdXJsZ2VuX2FwcF9pZCI6OTM2NjE5NzQzMzkyNDU5LCJjbGllbnRfbmFtZSI6ImlnIiwieHB2X2Fzc2V0X2lkIjo3OTc5MDEwNjY1NTI2MzksImFzc2V0X2FnZV9kYXlzIjo5LCJ2aV91c2VjYXNlX2lkIjoxMDA5OSwiZHVyYXRpb25fcyI6MTEsImJpdHJhdGUiOjY0OTU4LCJ1cmxnZW5fc291cmNlIjoid3d3In0%3D&ccb=17-1&_nc_gid=3No8p28oz5V-IertxgVR6w&_nc_zt=28&oh=00_AfhqP79H4ra1gOtGZeGWd7fbPkQFXJiFNDv4IBTUsIeuUw&oe=69189486"
    },
    "all_video_formats": [
      {
        "format_id": "dash-1139001661677971vd",
        "ext": "mp4",
        "height": 960,
        "width": 540,
        "vcodec": "vp09.00.30.08.00.01.01.01.00",
        "acodec": "none",
        "format_note": "DASH video",
        "url": "https://instagram.fknu1-2.fna.fbcdn.net/o1/v/t2/f2/m367/AQNCDCVwiH6Z0cnT8UvLCE9pFcjfR0T0y0H9mAhUPI5Ky5xILLLmkPrZubcl6nC_lQWhH_GfKB7bOVrxJI26EUlTNm_f403zjwr0pNI.mp4?_nc_cat=109&_nc_oc=AdnvZANwJ2HLW8ji6kKD4VPtKSXAbWRh9rCHlrNB2p17mg124ZcGs6RF6vCkGxQfV84&_nc_sid=9ca052&_nc_ht=instagram.fknu1-2.fna.fbcdn.net&_nc_ohc=sDCzrxQPLj0Q7kNvwFIOH6G&efg=eyJ2ZW5jb2RlX3RhZyI6ImlnLXhwdmRzLmNsaXBzLmMyLUMzLmRhc2hfcjJldmV2cDktcjFnZW4ydnA5X3EyMCIsInZpZGVvX2lkIjpudWxsLCJvaWxfdXJsZ2VuX2FwcF9pZCI6OTM2NjE5NzQzMzkyNDU5LCJjbGllbnRfbmFtZSI6ImlnIiwieHB2X2Fzc2V0X2lkIjo3OTc5MDEwNjY1NTI2MzksImFzc2V0X2FnZV9kYXlzIjo5LCJ2aV91c2VjYXNlX2lkIjoxMDA5OSwiZHVyYXRpb25fcyI6MTEsImJpdHJhdGUiOjEwNDM2NywidXJsZ2VuX3NvdXJjZSI6Ind3dyJ9&ccb=17-1&_nc_gid=3No8p28oz5V-IertxgVR6w&_nc_zt=28&oh=00_Afhr472JWc1xJAxWQ2BiKxjJklXcNxMhuG7ZajGKA1VkmQ&oe=69189B1A",
        "filesize": 149636
      },
      {
        "format_id": "2",
        "ext": "mp4",
        "height": 1136,
        "width": 640,
        "vcodec": null,
        "acodec": null,
        "format_note": null,
        "url": "https://instagram.fknu1-5.fna.fbcdn.net/o1/v/t2/f2/m86/AQMYjTQoki_9EefO83ko1R68rifeC6pANOFB1UeP3N7w2ifY3K_rfb11QrCut4Nttjdp5acRRtqgQXYmz4j-tgGwtk0opspH0P4Kzag.mp4?_nc_cat=106&_nc_oc=AdmZXecqHdjr9hDinw89N-yokaiOaAOyK57HX_09VUo-mEsmi3r2eonlY2UrQFsOXSE&_nc_sid=5e9851&_nc_ht=instagram.fknu1-5.fna.fbcdn.net&_nc_ohc=jSIb9yZhot4Q7kNvwHbRun-&efg=eyJ2ZW5jb2RlX3RhZyI6Inhwdl9wcm9ncmVzc2l2ZS5JTlNUQUdSQU0uQ0xJUFMuQzMuNzIwLmRhc2hfYmFzZWxpbmVfMV92MSIsInhwdl9hc3NldF9pZCI6Nzk3OTAxMDY2NTUyNjM5LCJhc3NldF9hZ2VfZGF5cyI6OSwidmlfdXNlY2FzZV9pZCI6MTAwOTksImR1cmF0aW9uX3MiOjExLCJ1cmxnZW5fc291cmNlIjoid3d3In0%3D&ccb=17-1&vs=18ac9be3b208a60a&_nc_vs=HBksFQIYUmlnX3hwdl9yZWVsc19wZXJtYW5lbnRfc3JfcHJvZC8xOTQ0RUIxMzk3NjhBMUUxMDc4NDA2M0Y1NDFDRTVCRl92aWRlb19kYXNoaW5pdC5tcDQVAALIARIAFQIYOnBhc3N0aHJvdWdoX2V2ZXJzdG9yZS9HSzl5R3lLdHlqWVhBMVlOQUVDX0dGV3Q4aGRzYnN0VEFRQUYVAgLIARIAKAAYABsCiAd1c2Vfb2lsATEScHJvZ3Jlc3NpdmVfcmVjaXBlATEVAAAm_pSamvrr6gIVAigCQzMsF0Am7peNT987GBJkYXNoX2Jhc2VsaW5lXzFfdjERAHX-B2XmnQEA&_nc_gid=3No8p28oz5V-IertxgVR6w&_nc_zt=28&oh=00_Afiat81TDSlabvOE6AIuDWII6JHcm0qujwO6WnjUwOP8AA&oe=6914AD67",
        "filesize": null
      },
      {
        "format_id": "dash-1554743825524626v",
        "ext": "mp4",
        "height": 1280,
        "width": 720,
        "vcodec": "vp09.00.31.08.00.01.01.01.00",
        "acodec": "none",
        "format_note": "DASH video",
        "url": "https://instagram.fknu1-5.fna.fbcdn.net/o1/v/t2/f2/m367/AQPvmH5w-FxbXqoyhorhfex-G4jupeAteWrvwHGVBgeQBPWG0xHk2gm0Nr4Zjf4IksH4JHaVBu-Mt7sCeTqSyBDr9c-4XeqAbPE8Too.mp4?_nc_cat=105&_nc_oc=AdlcNZO05iH4lLUNHoAd96EiUg-lQcwisNFzkwFltAGeUq_jcLMh4S5qIc6m_JLzlAM&_nc_sid=9ca052&_nc_ht=instagram.fknu1-5.fna.fbcdn.net&_nc_ohc=_UQWzx3kjngQ7kNvwFsH5vm&efg=eyJ2ZW5jb2RlX3RhZyI6ImlnLXhwdmRzLmNsaXBzLmMyLUMzLmRhc2hfcjJldmV2cDktcjFnZW4ydnA5X3EzMCIsInZpZGVvX2lkIjpudWxsLCJvaWxfdXJsZ2VuX2FwcF9pZCI6OTM2NjE5NzQzMzkyNDU5LCJjbGllbnRfbmFtZSI6ImlnIiwieHB2X2Fzc2V0X2lkIjo3OTc5MDEwNjY1NTI2MzksImFzc2V0X2FnZV9kYXlzIjo5LCJ2aV91c2VjYXNlX2lkIjoxMDA5OSwiZHVyYXRpb25fcyI6MTEsImJpdHJhdGUiOjE1OTk5MiwidXJsZ2VuX3NvdXJjZSI6Ind3dyJ9&ccb=17-1&_nc_gid=3No8p28oz5V-IertxgVR6w&_nc_zt=28&oh=00_AfieqwzVI_O5EESnTVfs9VFPYdjNjeH-XCRzSxDuxGxxnA&oe=6918BC16",
        "filesize": 229388
      },
      {
        "format_id": "dash-1097548965623617v",
        "ext": "mp4",
        "height": 1280,
        "width": 720,
        "vcodec": "vp09.00.31.08.00.01.01.01.00",
        "acodec": "none",
        "format_note": "DASH video",
        "url": "https://instagram.fknu1-5.fna.fbcdn.net/o1/v/t2/f2/m367/AQMA-kUL5AKuAbFElluVsit-2UJ8PVgABjDQtwpheqIZQpclloCvi2keKkRdfU71_1g9cdnFckxzWorkR2D7S7zykbKQtiWDo9qbeQc.mp4?_nc_cat=105&_nc_oc=Adm-Yn2gAqxEkbdrzZgZY2h0fOZbzhqFZTBz182U7K2uphkcgK4o3uRNaB6WPakC7LA&_nc_sid=9ca052&_nc_ht=instagram.fknu1-5.fna.fbcdn.net&_nc_ohc=-P_IH6W7y6cQ7kNvwHAIqbR&efg=eyJ2ZW5jb2RlX3RhZyI6ImlnLXhwdmRzLmNsaXBzLmMyLUMzLmRhc2hfcjJldmV2cDktcjFnZW4ydnA5X3E0MCIsInZpZGVvX2lkIjpudWxsLCJvaWxfdXJsZ2VuX2FwcF9pZCI6OTM2NjE5NzQzMzkyNDU5LCJjbGllbnRfbmFtZSI6ImlnIiwieHB2X2Fzc2V0X2lkIjo3OTc5MDEwNjY1NTI2MzksImFzc2V0X2FnZV9kYXlzIjo5LCJ2aV91c2VjYXNlX2lkIjoxMDA5OSwiZHVyYXRpb25fcyI6MTEsImJpdHJhdGUiOjIzMDkwMSwidXJsZ2VuX3NvdXJjZSI6Ind3dyJ9&ccb=17-1&_nc_gid=3No8p28oz5V-IertxgVR6w&_nc_zt=28&oh=00_AfjN5FnR65WJE2S9t9NYXGWOWECmhlzDVi-bE8eyUBDU1g&oe=6918ADF2",
        "filesize": 331054
      },
      {
        "format_id": "dash-1520899006032412v",
        "ext": "mp4",
        "height": 1280,
        "width": 720,
        "vcodec": "vp09.00.31.08.00.01.01.01.00",
        "acodec": "none",
        "format_note": "DASH video",
        "url": "https://instagram.fknu1-2.fna.fbcdn.net/o1/v/t2/f2/m367/AQOTu9qzwPypO3-iEdEyoAg8jfwLsC1cdblLof0ixLG5pDN6MxCLSbF5wf3-ehnmBc0Ujo8QGuhnfKA4DJ3DUbO8ayT2dRZdrnNRcxY.mp4?_nc_cat=104&_nc_oc=Adl9Rydm0Z1AwITyc-rsBr_EYEhuPFiDquiRFaJlqauNcc9IyI7zPVEJtdPTWHMix50&_nc_sid=9ca052&_nc_ht=instagram.fknu1-2.fna.fbcdn.net&_nc_ohc=iYnxCbiXtTcQ7kNvwHQxQG9&efg=eyJ2ZW5jb2RlX3RhZyI6ImlnLXhwdmRzLmNsaXBzLmMyLUMzLmRhc2hfcjJldmV2cDktcjFnZW4ydnA5X3E1MCIsInZpZGVvX2lkIjpudWxsLCJvaWxfdXJsZ2VuX2FwcF9pZCI6OTM2NjE5NzQzMzkyNDU5LCJjbGllbnRfbmFtZSI6ImlnIiwieHB2X2Fzc2V0X2lkIjo3OTc5MDEwNjY1NTI2MzksImFzc2V0X2FnZV9kYXlzIjo5LCJ2aV91c2VjYXNlX2lkIjoxMDA5OSwiZHVyYXRpb25fcyI6MTEsImJpdHJhdGUiOjMzMTcwOCwidXJsZ2VuX3NvdXJjZSI6Ind3dyJ9&ccb=17-1&_nc_gid=3No8p28oz5V-IertxgVR6w&_nc_zt=28&oh=00_Afh5gPUL6BdI4yFmhv8vpdi0CUsho7mSBRBTnnsR7Anurg&oe=691891ED",
        "filesize": 475586
      },
      {
        "format_id": "dash-4258077311141281v",
        "ext": "mp4",
        "height": 1280,
        "width": 720,
        "vcodec": "vp09.00.31.08.00.01.01.01.00",
        "acodec": "none",
        "format_note": "DASH video",
        "url": "https://instagram.fknu1-1.fna.fbcdn.net/o1/v/t2/f2/m367/AQNFgmb9nStSkYlDkS9PvmhrS0pA3XztAxXqXaTwh4I7XJbehqcukYuyq0gsICAIgzuH7VnfrAFZBtr66ibO2m9Sc5YX1vDDdfodpa8.mp4?_nc_cat=100&_nc_oc=AdkaNeZXNoZrkHnyD4HwUYO7qcsKe_BuSeoCLcSoO2g3r-IRzJiCOmlvYBnNsrMhTbY&_nc_sid=9ca052&_nc_ht=instagram.fknu1-1.fna.fbcdn.net&_nc_ohc=81FQj-RAPdkQ7kNvwFtEO7m&efg=eyJ2ZW5jb2RlX3RhZyI6ImlnLXhwdmRzLmNsaXBzLmMyLUMzLmRhc2hfcjJldmV2cDktcjFnZW4ydnA5X3E2MCIsInZpZGVvX2lkIjpudWxsLCJvaWxfdXJsZ2VuX2FwcF9pZCI6OTM2NjE5NzQzMzkyNDU5LCJjbGllbnRfbmFtZSI6ImlnIiwieHB2X2Fzc2V0X2lkIjo3OTc5MDEwNjY1NTI2MzksImFzc2V0X2FnZV9kYXlzIjo5LCJ2aV91c2VjYXNlX2lkIjoxMDA5OSwiZHVyYXRpb25fcyI6MTEsImJpdHJhdGUiOjUzMzI1NiwidXJsZ2VuX3NvdXJjZSI6Ind3dyJ9&ccb=17-1&_nc_gid=3No8p28oz5V-IertxgVR6w&_nc_zt=28&oh=00_AfjV09P__FvThVGM3CYsklcBRhzy6i8AaW1ibsr4ERedFw&oe=69189B05",
        "filesize": 764555
      },
      {
        "format_id": "dash-1084221166955463v",
        "ext": "mp4",
        "height": 1280,
        "width": 720,
        "vcodec": "vp09.00.31.08.00.01.01.01.00",
        "acodec": "none",
        "format_note": "DASH video",
        "url": "https://instagram.fknu1-1.fna.fbcdn.net/o1/v/t2/f2/m367/AQPjyczwvYTkDzc5dHo98lZDNGwNQyITnZLNpvl_EbcwfRiN6FZ3IPA7T3YhLELReELsP-fzQSTa8DSWcYvn6egSuXs-pv8AuKDXaDQ.mp4?_nc_cat=101&_nc_oc=AdnQJZg_xFAY56NUrOH87KTi0YtCGzsi6No1VJmolSQ028m97e2WNJ__mx_p6rqqR5Y&_nc_sid=9ca052&_nc_ht=instagram.fknu1-1.fna.fbcdn.net&_nc_ohc=hp4JR1nMxRwQ7kNvwHXiWLY&efg=eyJ2ZW5jb2RlX3RhZyI6ImlnLXhwdmRzLmNsaXBzLmMyLUMzLmRhc2hfcjJldmV2cDktcjFnZW4ydnA5X3E3MCIsInZpZGVvX2lkIjpudWxsLCJvaWxfdXJsZ2VuX2FwcF9pZCI6OTM2NjE5NzQzMzkyNDU5LCJjbGllbnRfbmFtZSI6ImlnIiwieHB2X2Fzc2V0X2lkIjo3OTc5MDEwNjY1NTI2MzksImFzc2V0X2FnZV9kYXlzIjo5LCJ2aV91c2VjYXNlX2lkIjoxMDA5OSwiZHVyYXRpb25fcyI6MTEsImJpdHJhdGUiOjgwNjU4OSwidXJsZ2VuX3NvdXJjZSI6Ind3dyJ9&ccb=17-1&_nc_gid=3No8p28oz5V-IertxgVR6w&_nc_zt=28&oh=00_Afh8RwRFDVN01XOfoAz9C3J9d_xb24ys2-sUbESibyWnmQ&oe=6918B11E",
        "filesize": 1156446
      },
      {
        "format_id": "dash-1505001830713047v",
        "ext": "mp4",
        "height": 1280,
        "width": 720,
        "vcodec": "vp09.00.31.08.00.01.01.01.00",
        "acodec": "none",
        "format_note": "DASH video",
        "url": "https://instagram.fknu1-3.fna.fbcdn.net/o1/v/t2/f2/m367/AQMrsga-hLhoytPXOQJkEGvT_eQuVDjv0PFZ1IbeBaqjUvykTbVFoYKii0s-D8sogvWkD2VZOpQnjTu8fGQkD3Lfqeff5FcTwewNQk4.mp4?_nc_cat=107&_nc_oc=Adkf7R9iE0GuL7hg_VBzBHvbBGl_narZHXZ4AWZa1CGRbhO1JCWK27hjbH2A-hS7aRU&_nc_sid=9ca052&_nc_ht=instagram.fknu1-3.fna.fbcdn.net&_nc_ohc=lQsBStztMC0Q7kNvwHbY7T7&efg=eyJ2ZW5jb2RlX3RhZyI6ImlnLXhwdmRzLmNsaXBzLmMyLUMzLmRhc2hfcjJldmV2cDktcjFnZW4ydnA5X3E4MCIsInZpZGVvX2lkIjpudWxsLCJvaWxfdXJsZ2VuX2FwcF9pZCI6OTM2NjE5NzQzMzkyNDU5LCJjbGllbnRfbmFtZSI6ImlnIiwieHB2X2Fzc2V0X2lkIjo3OTc5MDEwNjY1NTI2MzksImFzc2V0X2FnZV9kYXlzIjo5LCJ2aV91c2VjYXNlX2lkIjoxMDA5OSwiZHVyYXRpb25fcyI6MTEsImJpdHJhdGUiOjExOTcwNzEsInVybGdlbl9zb3VyY2UiOiJ3d3cifQ%3D%3D&ccb=17-1&_nc_gid=3No8p28oz5V-IertxgVR6w&_nc_zt=28&oh=00_AfgCBvxPEk0Gd-tcaeT4hM_kLI9UwQdmyxgAZ6-ImO5ERA&oe=69188DA8",
        "filesize": 1716300
      },
      {
        "format_id": "dash-1860006881288604v",
        "ext": "mp4",
        "height": 1920,
        "width": 1080,
        "vcodec": "vp09.00.40.08.00.01.01.01.00",
        "acodec": "none",
        "format_note": "DASH video",
        "url": "https://instagram.fknu1-4.fna.fbcdn.net/o1/v/t2/f2/m367/AQMjPpCTo_CpVcGToHUwWMbjqTCzY1DTIqG0-aDPqZBANJVHzIkyrdHQtCrC-wpLA9QWju5jly5BHYwph8Tabrd2RoiNWlj41tzuePM.mp4?_nc_cat=108&_nc_oc=AdmtKrz5tp-fekXycQOgJqK6M-utdWDsaEShTxu25g5ApWBrlZVAzFSmUf7zzRVTf1E&_nc_sid=9ca052&_nc_ht=instagram.fknu1-4.fna.fbcdn.net&_nc_ohc=1aXachW4B28Q7kNvwHglwQ_&efg=eyJ2ZW5jb2RlX3RhZyI6ImlnLXhwdmRzLmNsaXBzLmMyLUMzLmRhc2hfcjJldmV2cDktcjFnZW4ydnA5X3E5MCIsInZpZGVvX2lkIjpudWxsLCJvaWxfdXJsZ2VuX2FwcF9pZCI6OTM2NjE5NzQzMzkyNDU5LCJjbGllbnRfbmFtZSI6ImlnIiwieHB2X2Fzc2V0X2lkIjo3OTc5MDEwNjY1NTI2MzksImFzc2V0X2FnZV9kYXlzIjo5LCJ2aV91c2VjYXNlX2lkIjoxMDA5OSwiZHVyYXRpb25fcyI6MTEsImJpdHJhdGUiOjE2MTcxMDUsInVybGdlbl9zb3VyY2UiOiJ3d3cifQ%3D%3D&ccb=17-1&_nc_gid=3No8p28oz5V-IertxgVR6w&_nc_zt=28&oh=00_AfgbryacdruFXVINd209zo3Jrc2vzAvO6_hFAr2-85CE4w&oe=6918B1FD",
        "filesize": 2318524
      },
      {
        "format_id": "dash-809622628662293v",
        "ext": "mp4",
        "height": 1920,
        "width": 1080,
        "vcodec": "vp09.00.40.08.00.01.01.01.00",
        "acodec": "none",
        "format_note": "DASH video",
        "url": "https://instagram.fknu1-2.fna.fbcdn.net/o1/v/t2/f2/m367/AQP9kHe5A_PycBe6crVhmQXIcCbfMPcP_PqAWcDgb1AWNMqUyHKuwdcpSRGOd3n-_jBiKEafJ3aZI_LSmUd8HrwsRYWItkPnA-RrFpg.mp4?_nc_cat=104&_nc_oc=AdkBAqVCs0rAUVLYUJYwKFaa_nsLSVWppYwj2DvUrph-GzU3DHyqk2OV8TzpCm-I2GA&_nc_sid=9ca052&_nc_ht=instagram.fknu1-2.fna.fbcdn.net&_nc_ohc=cdonOdoH4usQ7kNvwFgYjxq&efg=eyJ2ZW5jb2RlX3RhZyI6ImlnLXhwdmRzLmNsaXBzLmMyLUMzLmRhc2hfcjJldmV2cDktcjFnZW4ydnA5LWhmcl9xOTAiLCJ2aWRlb19pZCI6bnVsbCwib2lsX3VybGdlbl9hcHBfaWQiOjkzNjYxOTc0MzM5MjQ1OSwiY2xpZW50X25hbWUiOiJpZyIsInhwdl9hc3NldF9pZCI6Nzk3OTAxMDY2NTUyNjM5LCJhc3NldF9hZ2VfZGF5cyI6OSwidmlfdXNlY2FzZV9pZCI6MTAwOTksImR1cmF0aW9uX3MiOjExLCJiaXRyYXRlIjoyNzU4NzQ1LCJ1cmxnZW5fc291cmNlIjoid3d3In0%3D&ccb=17-1&_nc_gid=3No8p28oz5V-IertxgVR6w&_nc_zt=28&oh=00_AfigMA_9njcKBOxkfA5_yFLftOaTvr9fqrRrUZC1Nls5DQ&oe=691890C1",
        "filesize": 3955350
      }
    ],
    "all_audio_formats": [
      {
        "format_id": "dash-830694942654978ad",
        "ext": "m4a",
        "height": null,
        "width": null,
        "vcodec": "none",
        "acodec": "mp4a.40.5",
        "format_note": "DASH audio",
        "url": "https://instagram.fknu1-6.fna.fbcdn.net/o1/v/t16/f2/m69/AQP9WSVFrTNIYHgetH3TPQsPoOhjOpg8ugW7-Di6BijewHnR4dJbAF_jXxNOZtMEyOrou5L81KqUffQH0TS2hSOW.mp4?strext=1&_nc_cat=102&_nc_oc=AdkpCcbCFRoiW8yeFAY6PBOjw98Fo28Lmpv2rjzilwzjwsF_LFA3u-V3yTlTJwJzhS4&_nc_sid=9ca052&_nc_ht=instagram.fknu1-6.fna.fbcdn.net&_nc_ohc=RifpNYSadMIQ7kNvwHw-VPP&efg=eyJ2ZW5jb2RlX3RhZyI6ImlnLXhwdmRzLmNsaXBzLmMyLUMzLmRhc2hfbG5faGVhYWNfdmJyM19hdWRpbyIsInZpZGVvX2lkIjpudWxsLCJvaWxfdXJsZ2VuX2FwcF9pZCI6OTM2NjE5NzQzMzkyNDU5LCJjbGllbnRfbmFtZSI6ImlnIiwieHB2X2Fzc2V0X2lkIjo3OTc5MDEwNjY1NTI2MzksImFzc2V0X2FnZV9kYXlzIjo5LCJ2aV91c2VjYXNlX2lkIjoxMDA5OSwiZHVyYXRpb25fcyI6MTEsImJpdHJhdGUiOjY0OTU4LCJ1cmxnZW5fc291cmNlIjoid3d3In0%3D&ccb=17-1&_nc_gid=3No8p28oz5V-IertxgVR6w&_nc_zt=28&oh=00_AfhqP79H4ra1gOtGZeGWd7fbPkQFXJiFNDv4IBTUsIeuUw&oe=69189486",
        "filesize": 92207
      }
    ],
    "feedback": "Scraped direct download URLs (no files downloaded)."
  }
]
```

---

## 🚀 Features & Highlights

- ✨ **No login required**
- ✨ **Supports multiple Reels in one run**
- ✨ **High success rate**
- ✨ **Returns clean & structured JSON**
- ✨ **Direct download links (video + audio)**
- ✨ **Multiple quality formats available**
- ✨ **Ideal for automation pipelines**

---

## 🎯 Benefits & Advantages

- ✅ Save bandwidth — no file downloads
- ✅ Faster execution
- ✅ Easy API integration
- ✅ Works for both single & bulk URLs
- ✅ Perfect for:
- Media archiving
- Social media analysis
- Content moderation
- Video processing pipelines
- Automation workflows

---

## 🧠 Best Practices

- ✔️ Always use **valid, public Instagram Reels URLs**
- ✔️ If a Reel fails, simply **re-run the actor**
- ✔️ Process URLs in reasonable batches
- ✔️ Store results directly from the Apify Dataset
- ✔️ Use `video_url` and `audio_url` immediately (links may expire)

---

## ⚠️ Possible Errors & How to Avoid Them

### ❌ Invalid URL

- **Cause:** URL is not a Reel
- ✅ **Fix:** Ensure the URL contains `/reel/`

---

### ❌ Private or Removed Reel

- **Cause:** Reel is private or deleted
- ✅ **Fix:** Use only public Reels

---

### ❌ Temporary Failure

- **Cause:** Temporary Instagram restriction
- ✅ **Fix:** Re-run the actor after a short time

---

### ❌ Empty Output

- **Cause:** Input list was empty
- ✅ **Fix:** Ensure `startUrls` is provided

---

## 📌 Important Notes

- This actor **does not download videos**
- Returned URLs are **direct media links**
- Output is optimized for **developers & automation**
- Internal processes and implementation details are intentionally hidden

---

## 📬 Support & Contact

👑 Need help or custom features?

📧 **Contact:** [alphascraper69@gmail.com](https://mail.google.com/mail/u/0/#inbox)

---

## ⭐ Final Words

If you need a **reliable, fast, and scalable Instagram Reels downloader**, this actor is built for you.

- 👉 Plug it into your workflow
- 👉 Run it at scale
- 👉 Get clean, structured results every time
- Happy scraping! 🚀✨

---

# Here my another actors:

## Youtube Iteams:

- [🎶 Youtube Audio Downloader (Video/Shorts)](https://console.apify.com/actors/lTUPL4gmLTDNXBeWw/source)
- [Youtube Video Downloader Advanced](https://console.apify.com/actors/XOpQsUkgGZLGSCJd0/source)
- [Youtube Video Downloader ( Soundless )](https://console.apify.com/actors/gFsczW1QplIquv9eL/source)
- [Youtube Video Downloader](https://console.apify.com/actors/9kZQcUlHZRKp1ilZA/source)
- [Youtube Video Details Scraper](https://console.apify.com/actors/On4VfiWjGnT79clm1/source)
- [Youtube Transcript Ninja (Subtitles)](https://console.apify.com/actors/eWrsJHhdeEbVHChpX/source)
- [Youtube Thumbnails Downloader & Scraper](https://console.apify.com/actors/YShot3wkL0HJdRkD0/source)
- [Youtube Tags or Hashtags Scraper](https://console.apify.com/actors/O1FU99ID2ccR5wcS8/source)
- [Youtube Tags Scraper](https://console.apify.com/actors/1wVokAhQLbbeeFVfR/source)
- [Youtube Shorts Scraper lite](https://console.apify.com/actors/bOyWDt1IbXZsadWRp/source)
- [Youtube Shorts Downloader Pro](https://console.apify.com/actors/bN1AjNRMops81rGkg/source)
- [Youtube Shorts Comments Scraper](https://console.apify.com/actors/ON1C4qgHaEQEhhEmI/source)
- [Youtube Community Posts Scraper](https://console.apify.com/actors/X38E51BParHFNaCw1/source)
- [Youtube Channel Id Scraper Pro](https://console.apify.com/actors/2uuIEovgGHcYjEKyN/source)
- [Youtube Video Transcript  Scraper ( Subtitles )](https://console.apify.com/actors/IEmSN6FkNn0tw10BA/source)
- [Youtube Video Comments Scraper](https://console.apify.com/actors/URh4zBT1aesfE8QKc/source)
- [Youtube Shorts Scraper  Pro](https://console.apify.com/actors/G4McyHJJzc2TbUSo6/source)
- [Youtube Shorts Scraper](https://console.apify.com/actors/XP0WgKweF1M83FnmR/source)
- [Youtube Channel Scraper](https://console.apify.com/actors/ufMZfwMgyHeaoDdAd/source)
- [YouTube Video Description Extractor](https://console.apify.com/actors/Xqae3CmxqT3HfHaJ5/source)
- [YouTube Hashtag Scraper](https://console.apify.com/actors/d4bYqQ0LWuczEgumx/source)
- [YouTube Description Scraper pro](https://console.apify.com/actors/OVymx0bku0C8gowB0/source)
- [YouTube Comments Scraper | Pay Per Result](https://console.apify.com/actors/ict6AecoJ85T4RthZ/source)
- [YouTube Channel ID Scraper](https://console.apify.com/actors/P9XlG8ylMGqfoelOg/source)

## Tiktok Iteams:

- [Tiktok Video Downloader](https://console.apify.com/actors/dlyQGIrqOracdqOeb/source)
- [Tiktok Video Details Scraper Pro](https://console.apify.com/actors/kZMMAHBehLOdG2FBb/source)
- [Tiktok Profile Scraper](https://console.apify.com/actors/C9mdCvPs7mDV8AYdd/source)
- [TikTok Video Scraper](https://console.apify.com/actors/7NjipRJbS73X9Io90/source)
- [TikTok Profile Videos Scraper](https://console.apify.com/actors/F6ar6Hu5STLp5mdAf/source)
- [TikTok Profile Scraper pro](https://console.apify.com/actors/3fmkMmoCBQ4SBIIAN/source)
- [TikTok Audio Downloader 🎵](https://console.apify.com/actors/jHipu7fQihSVhBE3x/source)

## Snapchat Iteams:

- [Snapchat Video Downloader (Spotlight )](https://console.apify.com/actors/yKz99HNmn4AgmhPOf/source)
- [Snapchat Video  Details Scraper (Spotlight)](https://console.apify.com/actors/fyV48EkRqcNoeq2kH/source)
- [Snapchat Followers Scraper](https://console.apify.com/actors/PxBiNYw0mgZOagGyD/source)
- [Snapchat Profile     Scraper](https://console.apify.com/actors/siCUsZdm6xmc3g7HF/source)
- [Snapchat Profile Scraper  Mini](https://console.apify.com/actors/qhkQO51Cv6iHJxdAs/source)

## Instagram Iteams:

- [Instagram video Downloader + Scraper](https://console.apify.com/actors/zIpixF6ZjlbelQDrY/source)
- [Instagram Video Downloader (Soundlss)](https://console.apify.com/actors/QQkJuhIQp4pexakls/source)
- [Instagram Thumbnail Scraper Video & Reels](https://console.apify.com/actors/z8JOosBY8hlqiUthl/source)
- [Instagram Reels  Downloader](https://console.apify.com/actors/VRbovYCWXTZXuVaN2/source)
- [Instagram Profile URL to Username Converter & Extractor](https://console.apify.com/actors/FOApkedA1VuG6ncno/source)
- [Instagram Profile Scraper](https://console.apify.com/actors/5dvorBkg7ccX95wAg/source)
- [Instagram Post Videos Downloader](https://console.apify.com/actors/h95ZexZ0ifOX4JEYQ/source)
- [Instagram Followers Scraper](https://console.apify.com/actors/c55pdH9mCE02sj7Dg/source)
- [Instagram Audio Downloader](https://console.apify.com/actors/MQRNuEHUqKreEi8gI/source)
- [Instagram Video Scraper + Downloader](https://console.apify.com/actors/63Z5eSy3IxgdIEYOX/source)
- [Instagram Video  scraper Advanced](https://console.apify.com/actors/79ng2nukXLzUn0aWg/source)
- [Instagram Video Details  scraper](https://console.apify.com/actors/VLyBXSwQpHTFwUcds/source)
- [Instagram Reels Details scraper](https://console.apify.com/actors/oGR3xfeXTuIirhdlZ/source)
- [Instagram Followers Scraper Pro](https://console.apify.com/actors/MqW3EtUZXm6OHdvcI/source)

## Facebook Iteams:

- [Facebook reels Downloader  (Separate audio or video)](https://console.apify.com/actors/nuvIRaMeRIzz3cfxK/source)
- [Facebook Video Downloader advanced](https://console.apify.com/actors/2SU8ZuABbAVFNKMZa/source)
- [Facebook Video Details Scraper Advanced](https://console.apify.com/actors/umYouAXm92472jIdY/source)
- [Facebook Video Details Scraper](https://console.apify.com/actors/cQi4k63arffL6Cn0m/source)
- [Facebook Transcript & Subtitle scraper](https://console.apify.com/actors/hMNe1QYDOtcTc95qI/source)
- [Facebook Thumbnail Downloader Video & Reels](https://console.apify.com/actors/9SmYiqGTUia29Yd1Y/source)
- [Facebook Reels Downloader Advanced](https://console.apify.com/actors/3Zdnp9TnvltdoC44T/source)
- [Facebook Reels Details Scraper  Best and  Affordable](https://console.apify.com/actors/nuzr418MKJltywrCh/source)
- [Facebook Reels Details Scraper](https://console.apify.com/actors/OGBA89e5Ki6Y5amko/source)
- [Facebook Page Details Scraper](https://console.apify.com/actors/PL9nP9BrKDSsKwSZF/source)
- [Facebook Audio Downloader](https://console.apify.com/actors/uVrcf4OJ9VW8iCybQ/source)

## Amazon Iteams:

- [Amazon Search Scraper](https://console.apify.com/actors/YcgJR1WP1cHJhHzvH/source)
- [Amazon Product Details Scraper](https://console.apify.com/actors/1twpltijc10KFaVeb/source)