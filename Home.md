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
  and is not the constant it looks like. Also how a sound is *chosen*: a
  creature declares what it can do, a place declares what can be heard there,
  and two flags in the file say which of the two a sound is.

- **[Weather and sky](Weather-And-Sky)** - the twenty-odd `weat/<name>`
  directories a zone can ship, how many of them it usually does, and the
  `1`-suffixed tier that looks like the double-strength weathers.

- **[Dialogue](Dialogue)** - every line a zone's people can say, and the
  menus under them. An offset table and an XOR, with the choices living in
  the text itself.

- **[File ids](File-Ids)** - what is computed from a zone number, what comes
  from a race, and what is one shared copy the whole game points at.

- **[Events](Events)** - where cutscenes live: one file per zone, one block
  per entity, found by the id the server just sent. The bytecode inside is
  still closed.

- **[Items](Items)** - four files hold every item in the game, and they are the
  same four twice, once per language. A fixed record at the item's own id, every
  byte rotated five bits, and an icon that turns out to be an ordinary Windows
  bitmap. Also how the bags arrive from the server, and why equipment is a
  pointer rather than a thing.

- **[Skeletons](Skeletons)** - bones carry no names, so finding one means
  finding it by shape. The head is the bone with eyes, which also says which
  way it nods.

- **[Effect generators](Effect-Generators)** - the 0x05 chunks that place
  things in a zone, which is how torches, sprites and now ambient sound all
  find out where they go.

- **[Coordinates and rotation](Coordinates-And-Rotation)** - which way is up,
  which way is north, and the sign flips between the file and the screen.

- **[Entity visibility](Entity-Visibility)** - what the server says is there
  against what should actually be drawn.

- **[Water](Water)** - how a zone's water is described and drawn.

## What we would rather you took from this

Two things cost us a day between them, so they are worth saying plainly:

**Model file = `100 + zone` is only true for the early zones.** It holds long
enough to look like a rule and then quietly stops. Use the client's file table.

**A music track's sample rate is in the file, and it is not always 44100.** It
is stored as two values that add up to it, which reads like a checksum. Twenty-
nine of a retail install's hundred and eleven tracks are 48000; played at 44100
they run nine per cent slow, and sound flat rather than wrong.

**Nothing in the game maps a creature to the noise it makes, and nothing
needs to.** We spent a while looking for that table and wrote down that it must
be compiled into the retail client. It is not: a DAT declares its own sounds,
and the chunk's four-character name says what each one is for. The creature can
simply be asked. The same trick gives a zone its ambience - a sound and a
generator sharing a directory means the generators are saying where that sound
is heard from.

**The little coloured orbs are letters.** An item description writes an
elemental resistance as `0xEF` and one more byte, not as a word, because the
client draws it from the glyph sheet the way it draws an `A`. The eight of them
sit in the menu DAT under the group `font`, and the same eight are the day
beside the clock and the weather beside the time. One table serves all four.

**A city zone's DAT is only its shell.** The insides of its buildings are
separate files. Windurst Waters is one file plus twenty-two more, and a client
that loads only the first draws about three-fifths of the world - correctly, and
with every room empty.

## Corrections welcome

If something here is wrong, we would rather know. Much of this is other
people's knowledge written down, and the parts that are ours were arrived at by
being wrong first.
