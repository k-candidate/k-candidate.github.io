---
layout: post
title: "Multimedia Handling Resources: Audio/Video Editing"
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

## Add Background Music to a Video (MKV to MP4)

Download royalty-free music tracks:
- [Pixabay Music](https://pixabay.com/music/): Free for commercial and non-commercial use with no attribution required.
- YouTube Audio Library: Accessible via YouTube Studio; filter by mood/genre (most tracks require zero attribution).
- [Free Music Archive](https://freemusicarchive.org/): Great for indie/acoustic tracks; filter by CC0 (Public Domain) or CC BY (credit the artist).
- [Incompetech](https://incompetech.com/music/royalty-free/music.html): Large library of cinematic/world themes; free with attribution text

Combine multiple MP3 tracks into a single audio file:
```bash
# Create a file list of all MP3s in the current directory
for f in *.mp3; do echo "file '$f'" >> mylist.txt; done

# Merge them without re-encoding (fast, works if sample rates/bitrates match)
ffmpeg -f concat -safe 0 -i mylist.txt -c copy combined_music.mp3

# Fallback: Re-encode while merging if tracks have different bitrates/sample rates
ffmpeg -f concat -safe 0 -i mylist.txt combined_music.mp3
```

Option A: Replace audio (or add audio to a silent video) & remux MKV to MP4:
```bash
# Explicitly map video from input 0 and audio from input 1 (prevents keeping a silent original audio track)
# Converts audio to AAC for MP4 compatibility and cuts audio when the video ends (-shortest)
ffmpeg -i input.mkv -i combined_music.mp3 -map 0:v:0 -map 1:a:0 -c:v copy -c:a aac -shortest output.mp4
```

Option B: Mix background music with existing video audio & remux MKV to MP4:
```bash
# Lowers music to 20% volume and mixes it with the original video's audio track
ffmpeg -i input.mkv -i combined_music.mp3 \
  -filter_complex "[1:a]volume=0.2[music];[0:a][music]amix=inputs=2:duration=first[a]" \
  -map 0:v:0 -map "[a]" -c:v copy -c:a aac output.mp4

# Note: If MP4 rejects the MKV video codec with '-c:v copy', replace it with '-c:v libx264 -crf 23 -preset fast'
```

---

More tricks to come (if I ever need them) ...
