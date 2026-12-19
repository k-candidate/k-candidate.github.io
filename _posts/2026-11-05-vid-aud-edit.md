---
layout: post
title: "Some Multimedia (Audio/Video) Handling Resources"
date: 2026-11-05 01:00:00-0000
categories:
---

This post is just some personal notes about handling audio and video files.  
I will be dumping in here commands, links etc, now that I am experimenting with including audio and/or video in some of my posts.

## Remove last x seconds from a video

```bash
# Find the total duration of the video in seconds
ffprobe -i input.mp4 -show_entries format=duration -v quiet -of csv="p=0"

# Subtract 2 seconds from that total duration
dur=$(ffprobe -i input.mp4 -show_entries format=duration -v quiet -of csv="p=0")
new_end=$(awk "BEGIN {print $dur - 2}")
ffmpeg -i input.mp4 -t "$new_end" -c copy output.mp4
```

## Metadata

```bash
# View all metadata
exiftool video.mp4

# Remove all clearable metadata (leaves a backup copy)
exiftool -all= video.mp4

# Remove metadata directly without saving a backup
exiftool -overwrite_original -all= video.mp4

# ExifTool might leave some stuff. FFmpeg completely strips everything
ffmpeg -i input.mp4 -map_metadata -1 -c:v copy -c:a copy output.mp4
```

## Blur specific regions, trim start, and encode with NVIDIA GPU

```bash
# 1. Test on a 120-second slice first (skips first 18s, blurs two regions at specific timestamps)
ffmpeg -y -fflags +genpts -ss 18 -t 120 \
-i input.mkv \
-filter_complex "\
[0:v]crop=1920:38:0:108,gblur=sigma=20[blur_bookmarks]; \
[0:v]crop=560:430:680:390,gblur=sigma=30[blur_modal]; \
[0:v][blur_bookmarks]overlay=0:108:enable='between(t,0,85)'[tmp]; \
[tmp][blur_modal]overlay=680:390:enable='between(t,8,16)'[out]" \
-map "[out]" -map 0:a -c:v h264_nvenc -preset p4 -cq 20 -c:a copy \
-avoid_negative_ts make_zero test_blur.mkv

# 2. Run on the full video once alignment and timing look good
ffmpeg -y -fflags +genpts -ss 18 \
-i input.mkv \
-filter_complex "\
[0:v]crop=1920:38:0:108,gblur=sigma=20[blur_bookmarks]; \
[0:v]crop=560:430:680:390,gblur=sigma=30[blur_modal]; \
[0:v][blur_bookmarks]overlay=0:108:enable='between(t,0,85)'[tmp]; \
[tmp][blur_modal]overlay=680:390:enable='between(t,8,16)'[out]" \
-map "[out]" -map 0:a -c:v h264_nvenc -preset p4 -cq 20 -c:a copy \
-avoid_negative_ts make_zero output_blurred.mkv

# How the flags work:
# -fflags +genpts & -avoid_negative_ts make_zero: Fix negative OBS timestamps to prevent green frames at start/end.
# -ss 18: Skip the first 18 seconds (all overlay 'between' timers are relative to this new 0s mark).
# crop=W:H:X:Y & gblur=sigma=20: Crop a rectangle (width, height, x, y) and apply Gaussian blur.
# overlay=X:Y:enable='between(t,start,end)': Place the blurred box back only during the specified second range.
# -c:v h264_nvenc -preset p4 -cq 20: Offload H.264 encoding to an NVIDIA GPU at constant quality.
# CPU fallback (no NVIDIA GPU): Replace '-c:v h264_nvenc -preset p4 -cq 20' with '-c:v libx264 -preset veryfast -crf 20'.
```

## Strip audio and remux MKV to MP4 (no re-encoding)

```bash
# Removes audio (-an), resets timestamps, and moves metadata to the front (+faststart) for web playback
ffmpeg -y -fflags +genpts -i output_blurred.mkv \
-c:v copy -an -avoid_negative_ts make_zero -movflags +faststart \
output_final.mp4
```

More tricks to come (if I ever need them) ...
