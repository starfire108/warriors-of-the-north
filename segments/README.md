# Warriors of the North - Complete Edit

Source: "Nordic Viking Music - Warriors of the North" by Nordic Echoes
YouTube: https://www.youtube.com/watch?v=SfNKdPYVEnM

The original track (3:55) cuts off mid-chorus. This edit completes the song
by splicing segments from the original audio.

## Segments

| File | Source Timestamp | Duration | Description |
|------|-----------------|----------|-------------|
| seg_a.wav | 0:00 - 3:43.2 | 223.2s | Full original track up to end of verse 3 + 1.2s instrumental tail (incomplete chorus removed) |
| seg_chorus1.wav | 1:19 - 1:56.90 | 37.9s | Chorus 1 vocals + instrumental tail (used after verse 3) |
| seg_verse3.wav | 3:08.6 - 3:43.2 | 34.6s | Verse 3 repeat + 1.2s instrumental tail |
| seg_chorus2.wav | 1:19 - 1:56.9 | 37.9s | Chorus 1 vocals + instrumental tail (used as final chorus) |

## Assembly

```
seg_a.wav
  --[0.2s crossfade]-->
seg_chorus1.wav
  --[0.2s crossfade]-->
seg_verse3.wav
  --[0.2s crossfade]-->
seg_chorus2.wav
  --[5s fade out]-->
  END
```

## Final Track Timeline

| Time  | Event |
|-------|-------|
| 0:00  | Track starts (intro) |
| ~0:45 | Verse 1 vocals |
| ~1:19 | Chorus 1 |
| ~1:56 | Verse 2 vocals |
| ~2:31 | Chorus 2 |
| ~2:56 | Instrumental break |
| ~3:08 | Verse 3 vocals |
| 3:43  | Crossfade (0.2s) -> Chorus + instrumental tail |
| ~4:00 | Chorus vocals end, instrumental tail plays |
| 4:21  | Crossfade (0.2s) -> Verse 3 repeat |
| ~4:55 | Verse 3 vocals end + 1.2s instrumental tail |
| 4:56  | Crossfade (0.2s) -> Final Chorus + instrumental tail |
| ~5:13 | Final chorus vocals end, instrumental tail plays |
| 5:28  | Fade out begins (5s) |
| 5:33  | Track ends |

## Rebuild Command

```bash
ffmpeg -y \
  -i seg_a.wav \
  -i seg_chorus1.wav \
  -i seg_verse3.wav \
  -i seg_chorus2.wav \
  -filter_complex "
    [0:a][1:a]acrossfade=d=0.2:c1=tri:c2=tri[a01];
    [a01][2:a]acrossfade=d=0.2:c1=tri:c2=tri[a012];
    [a012][3:a]acrossfade=d=0.2:c1=tri:c2=tri[a0123];
    [a0123]afade=t=out:st=327.20:d=5[out]
  " \
  -map "[out]" \
  warriors_north_complete.wav

ffmpeg -y -i warriors_north_complete.wav -codec:a libmp3lame -b:a 320k warriors_north_complete.mp3
```
