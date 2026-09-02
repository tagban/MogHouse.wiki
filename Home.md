# MogHouse

Notes on Final Fantasy XI's data files, written while building a client from
scratch against them.

This exists because the answers are scattered. Some of it is in LandSandBoat's
source, some in tools like AltanaViewer and POLUtils, some only in the files
themselves - and some of what is written down elsewhere is out of date or was
never quite right. Everything here was checked against the retail files before
it went in, and where something is inferred rather than verified, it says so.

## Pages

- **[Object mapping](Object-Mapping)** - how the server names a thing and where
  its model actually lives. The look byte and what it really means, where the
  fields sit in each entity packet, doors as packed four-character names,
  creature models, and the table of which DAT files hold a zone's building
  interiors.

- **[Audio formats](Audio-Formats)** - `.bgw` music and `.spw` sound effects,
  which are the same format under two names. The 48-byte headers, the
  PlayStation ADPCM the pair of them share, how to tell mono from stereo when
  nothing says which it is, and the sample rate that is split across two fields
  and is not the constant it looks like.

## What we would rather you took from this

Two things cost us a day between them, so they are worth saying plainly:

**Model file = `100 + zone` is only true for the early zones.** It holds long
enough to look like a rule and then quietly stops. Use the client's file table.

**A music track's sample rate is in the file, and it is not always 44100.** It
is stored as two values that add up to it, which reads like a checksum. Twenty-
nine of a retail install's hundred and eleven tracks are 48000; played at 44100
they run nine per cent slow, and sound flat rather than wrong.

**A city zone's DAT is only its shell.** The insides of its buildings are
separate files. Windurst Waters is one file plus twenty-two more, and a client
that loads only the first draws about three-fifths of the world - correctly, and
with every room empty.

## Corrections welcome

If something here is wrong, we would rather know. Much of this is other
people's knowledge written down, and the parts that are ours were arrived at by
being wrong first.
