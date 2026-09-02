# Audio formats

How Final Fantasy XI stores its music and its sound effects, and how to decode
both.

They are the same format wearing two names. Music is `.bgw` under
`sound/win/music/data/`, sound effects are `.spw` under `sound/win/se/seNNN/`,
and once past the header they are the same two encodings: PlayStation ADPCM, or
plain 16-bit PCM. Everything below was read out of a retail install and checked
across every file in it - 111 music tracks and 9,459 sound effects.

## The headers

Both are 48 bytes. The fields do not sit at the same offsets, because the magic
strings are different lengths and the sound effects carry one extra field, but
they are recognisably the same structure.

### `.bgw` - music

| offset | field |
|---|---|
| `+0x00` | `"BGMStream"`, then zero padding |
| `+0x10` | file size |
| `+0x14` | track number - matches the digits in the filename |
| `+0x18` | blocks |
| `+0x1c` | the block to loop back to, or `0xFFFFFFFF` for none |
| `+0x20` | sample rate, first half - see below |
| `+0x24` | sample rate, second half |
| `+0x28` | where the audio starts; 48 in every file |

### `.spw` - sound effects

| offset | field |
|---|---|
| `+0x00` | `"SeWave"`, then two zero bytes |
| `+0x08` | file size |
| `+0x0c` | encoding: `0` ADPCM, `1` PCM, `3` something else |
| `+0x10` | the file's own number within its folder |
| `+0x14` | blocks |
| `+0x18` | the block to loop back to, or `-1` for none |
| `+0x1c` | sample rate, first half |
| `+0x20` | sample rate, second half |
| `+0x24` | where the audio starts; 48 in every file |
| `+0x2c` | samples per block: 16 for ADPCM, 1 for PCM |

## The sample rate is split in two, and it is not a constant

This is the part worth knowing, because getting it wrong is quiet rather than
obvious.

The rate is stored as **two values that add up to it**, wrapping at 32 bits. In
music that is `+0x20` and `+0x24`; in sound effects, `+0x1c` and `+0x20`. Either
half is free to be anything, so it is not a checksum - one is chosen and the
other is the rate minus it.

It reads like a constant if you only look at the sound effects, because all
9,459 of them come to **48000**. The music gives it away: **82 tracks are 44100
and 29 are 48000**. A player that assumes 44100 - which is the obvious guess,
and which ours did - runs those 29 about nine per cent slow. That does not sound
broken. It sounds like a slightly flat recording, which is why it survived a
long time.

## Working out the encoding

Neither format states its channel count. It comes out of the arithmetic:

    payload = file size - data offset
    stride  = payload / blocks          # bytes per block, always whole

For **ADPCM** (`+0x2c` is 16), a block is 16 samples and costs nine bytes per
channel, so `channels = stride / 9`. Music is always 18 - stereo. Sound effects
are 9 or 18.

For **PCM** (`+0x2c` is 1), a "block" is one sample at two bytes a channel, so
`channels = stride / 2`.

Across a retail install's sound effects:

| `+0x0c` | `+0x2c` | stride | files | what it is |
|---|---|---|---|---|
| 0 | 16 | 9 | 6,700 | ADPCM mono |
| 0 | 16 | 18 | 720 | ADPCM stereo |
| 1 | 1 | 2 | 996 | PCM mono |
| 1 | 1 | 4 | 72 | PCM stereo |
| 3 | 0 | - | 940 | not identified |

Encoding `3` is the remaining tenth. `+0x14` does not count blocks of any size
that divides its payload, so whatever that field means there, it is not the same
thing. Nothing in the client needs it yet.

## The codec

The ADPCM is the PlayStation's, unchanged: four predictors, a per-block shift,
and two 4-bit differences per byte.

A nine-byte block is one header byte and eight data bytes. The header byte
carries the **predictor in the high nibble and the shift in the low** one. Each
data byte holds two samples, **low nibble first** - they run in the order the
nibbles are written, not the order they read in a hex dump. Each nibble is
signed 4-bit, and a sample is

    sample = (nibble << (12 - shift)) + f0[predictor] * previous + f1[predictor] * the one before that

clamped to 16 bits, with the two filter tables as sixty-fourths:

| predictor | f0 | f1 |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 60/64 | 0 |
| 2 | 115/64 | −52/64 |
| 3 | 98/64 | −55/64 |
| 4 | 122/64 | −60/64 |

A predictor above 4 does happen; treat it as 0.

Stereo interleaves by block rather than by sample: the first nine bytes are the
left channel's sixteen samples and the next nine are the right's, so a decoder
holds two samples of history **per channel** and writes them out interleaved
afterwards.

### Looping keeps its history

The block named at the loop field is a difference from the two samples before
it, exactly as any other block is. Seeking back to it and clearing the predictor
history puts a click at every loop. Keep the history.

## How the codec was identified

It was not documented anywhere we could find, so it was argued from the files:

- Every payload is exactly `blocks * 18` for the count in the header, which is a
  block size rather than a coincidence.
- The two nine-byte halves of a block have first bytes that track each other the
  way correlated stereo does.
- Splitting that byte as PS-ADPCM does - predictor high, shift low - puts every
  one of them inside the range the filter table is indexed by. A wrong split
  would not.
- Decoded on that assumption, the result has an autocorrelation of 0.995 at one
  sample. That is a waveform. Noise does not do that.

## Decoding one

`tools/spwdecode.py` in the client repository writes WAVs:

    python3 tools/spwdecode.py "$FFXI/sound/win/se/se000/"*.spw --out /tmp/wav

It reads the rate out of the file and handles both encodings and both channel
counts, skipping encoding `3`.

## Where they are

    sound/win/music/data/musicNNN.bgw     111 files
    sound/win/se/seNNN/seNNNNNN.spw       9,459 files in 392 folders

The sound-effect folders are numbered but not obviously grouped by kind, and
there is no index we have found. `sound/win/se/_bitInfo.inf` is four bytes and
has not been worked out.

Zone-embedded sound effects are a separate thing again - chunk type `0x3D`,
"SeSep", inside the zone DATs - and are not covered here.
