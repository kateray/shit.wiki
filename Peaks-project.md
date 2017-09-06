ffmpeg

[basic usage](https://trac.ffmpeg.org/wiki/Create%20a%20thumbnail%20image%20every%20X%20seconds%20of%20the%20video)

Get a single frame from file `input.flv` at 14 seconds 435 milliseconds and save as `out.png`:

`ffmpeg -i input.flv -ss 00:00:14.435 -vframes 1 out.png`

extract srt file
`ffmpeg -i Twin.Peaks.S03E08.mkv out.srt`