To embed a video, you’ll need the ID of the video. On YouTube, that’s found at `https://www.youtube.com/watch?v=YOUR_VIDEO_ID_IS_RIGHT_HERE`. On Vimeo videos it’s at `https://vimeo.com/YOUR_VIDEO_ID_IS_RIGHT_HERE`. The tag to use for videos is then:

```liquid
{% embed_video video_provider='vimeo' video_id='qWeRtY1' %}
```

Currently the only video providers we support are `vimeo` and `youtube`.
