# Linux video devices

The R200 camera is recognised by Linux.  Plugging one in on an 18.04 system gives /dev/video0, /dev/video1, and /dev/video2.

On a 22.04 system with 5.15.0-52-generic kernel gives /dev/video0, /dev/video1, /dev/video2, /dev/video3, /dev/video4, and /dev/video5.

Only video0, video2, and video4 are readable.

```ffprobe -v quiet -print_format json -show_format -show_streams /dev/video0``` gives

```
{
    "streams": [
        {
            "index": 0,
            "codec_name": "rawvideo",
            "codec_long_name": "raw video",
            "codec_type": "video",
            "codec_tag_string": "YUY2",
            "codec_tag": "0x32595559",
            "width": 320,
            "height": 962,
            "coded_width": 320,
            "coded_height": 962,
            "closed_captions": 0,
            "has_b_frames": 0,
            "pix_fmt": "yuyv422",
            "level": -99,
            "refs": 1,
            "r_frame_rate": "60/1",
            "avg_frame_rate": "60/1",
            "time_base": "1/1000000",
            "start_pts": 81763894994,
            "start_time": "81763.894994",
            "bit_rate": "295526400",
            "disposition": {
                "default": 0,
                "dub": 0,
                "original": 0,
                "comment": 0,
                "lyrics": 0,
                "karaoke": 0,
                "forced": 0,
                "hearing_impaired": 0,
                "visual_impaired": 0,
                "clean_effects": 0,
                "attached_pic": 0,
                "timed_thumbnails": 0
            }
        }
    ],
    "format": {
        "filename": "/dev/video0",
        "nb_streams": 1,
        "nb_programs": 0,
        "format_name": "video4linux2,v4l2",
        "format_long_name": "Video4Linux2 device grab",
        "start_time": "81763.894994",
        "bit_rate": "295526400",
        "probe_score": 99
    }
}
```

To extract a single frame use ```ffmpeg  -i /dev/video0 -frames:v 1 -q:v 2 output.png```