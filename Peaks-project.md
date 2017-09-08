[ffmpeg](https://www.ffmpeg.org/) - command line tool for doing stuff w/video

[full list of fmpeg flags](http://ubwg.net/b/full-list-of-ffmpeg-flags-and-options)

[basic usage](https://trac.ffmpeg.org/wiki/Create%20a%20thumbnail%20image%20every%20X%20seconds%20of%20the%20video)

### Get a single frame from file `input.flv` at 14 seconds 435 milliseconds and save as `out.png`:

`ffmpeg -i input.flv -ss 00:00:14.435 -vframes 1 out.png`

### extract srt file

`ffmpeg -i MOVIE_FILE.mkv SUBS_FILE.srt`

### extract one frame at 00:00:12.106 into a png file with subtitle (slowly)

`ffmpeg -i MOVIE_FILE.mkv -ss 00:00:12.106 -vf subtitles=MOVIE_FILE.mkv -vframes 1 IMAGE_FILE.png`

### extract one frame at 00:00:12.106 into a png file with subtitle (fast)

`ffmpeg -ss 12.33 -i Twin.Peaks.S03E08.mkv -copyts -af asetpts=PTS-12.33/TB -vf ass=out.ass,setpts=PTS-12.33/TB -frames:v 1 out2.jpg`

[Create a thumbnail image every X seconds of the video](https://trac.ffmpeg.org/wiki/Create%20a%20thumbnail%20image%20every%20X%20seconds%20of%20the%20video)


### Manipulate subtitle format
Most basic way is to use force_style option: https://stackoverflow.com/questions/21363334/how-to-add-font-size-in-subtitles-in-ffmpeg-video-filter/21369850#21369850

But better way is [Aegisub](http://www.aegisub.org/)

(good post on using aegisub)[https://stackoverflow.com/questions/25870169/how-to-set-background-to-subtitle-in-ffmpeg]

## 
### sync image file with dreamhost
`rsync -av --delete image-list.json kraykray@kraykray.dreamhosters.com:~/Peaks`

then after `ssh kraykray.dreamhosters.com -lkraykray`
