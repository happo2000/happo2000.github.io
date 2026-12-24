# Airship Piano songs

Song files for the piano in the Airship Piano VRChat world. The world downloads `index.txt` and
the songs in `songs/` from this site. They are generated from MIDI files and aren't meant to be
edited by hand: change the source list in the world project and rebuild.

## Velocity normalization

Performances with an average note-on velocity of 85 or higher are attenuated uniformly toward an
average of 70, with a maximum of 100, rounding to MIDI integers. This preserves their
relative dynamics, duration and pedal events. The index marks each affected performance as
velocity normalized. The original source MIDI files are retained in the project.

## Licence and credits

### Classical pieces (piano-midi.de)

The MIDI performances are by **Bernd Krueger**, from http://www.piano-midi.de, licensed under
[CC BY-SA 3.0 Germany](http://creativecommons.org/licenses/by-sa/3.0/de/deed.en). The files
here are adaptations: they were converted to a compact note format for in-world playback.
They are distributed under the same licence, CC BY-SA 3.0 DE.

The compositions themselves are in the public domain.

### Cameron Lee Simpson

Stingray Stew, Root Canal Rag, Black Cobra Rag, Kutlery Katastrophe, Comedic Simplicity,
Dainlee's Rag, The Night Creeper, Melancholy Memoirs, Honey Bun Blues, Skibidi Brainrot, Dallas,
Sweet Violets, Summer Mood, Serendipitous Syncopations, Placid Pleasantries, U-Phonic,
Snowday!, My Lucky Stars, Threading The Needle, Mosquito Rag, Ramen Noodle Rag,
Right On Time, Jolly Follies, Mid-West Blues, Oreo Blues, Flowering Rag,
Five Dollar Fox-Trot, Amulet Rag, Gosh Darn Vase, Xtra Baggage, Yippee,
The Sunset, 67, Quartz & Quarters, Red Veil Rag, Cherry Blossom Rag,
Hospitality Blues, Hedge Trimmers and Black Walnut Rag are composed by **Cameron Lee Simpson** and licensed under
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The files here are adaptations:
they were converted from his MIDI files to the same note format. They are distributed under the
same licence, CC BY-SA 4.0.

### Mutopia Project — solo piano

Additional solo-piano MIDI files come from [The Mutopia Project](https://www.mutopiaproject.org/).
Each song retains its own Public Domain, CC BY or CC BY-SA terms; the other collections' licences
do not apply to these files. See [the per-song credits and licence links](mutopia-credits.md).
The MIDI files were converted to the world's compact note format. Public-domain entries remain
public domain; CC BY and CC BY-SA conversions are distributed under their original licences.

### GiantMIDI-Piano

Performances from the [GiantMIDI-Piano](https://github.com/bytedance/GiantMIDI-Piano) v1.2 dataset by
**Qiuqiang Kong, Bochen Li, Jitong Chen and Yuxuan Wang** ([paper](https://arxiv.org/abs/2010.07061))
are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The song files are
adaptations converted to the world's compact note format, with individual pieces extracted from
collections where applicable. See [the per-song source and modification credits](giantmidi-credits.md).
