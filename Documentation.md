# How to use the library
A simple tutorial for how to use this neat tool!

## Via code
Somewhere in your mod initializer, have a line like this. Let's use cinderscapes as a mod example.
```java
Panorama.addBuiltInPanorama(new Panorama("cinderscapes:cinderscapes_nether", new Identifier("cinderscapes", "textures/panorama/nether"), new Identifier("music.nether.nether_wastes"), 5));
// Or using a custom Music Sound
Panorama.addBuiltInPanorama(new Panorama("cinderscapes:cinderscapes_nether", new Identifier("cinderscapes", "textures/panorama/nether"), new MusicSound(new SoundEvent(new Identifier("music.nether.nether_wastes")), 20, 600, true), 5));
```
The first string being the name in which config uses, the second identifier being the identifier to the textures, the third identifier being what music plays, and the last integer being the weight, or how often that one is chosen.

Cinderscapes puts in cinderscapes:cinderscapes_nether as its name, so people know what it's from and for! Cinderscapes uses cinderscapes:textures/panorama/nether to identify what textures to use for the panorama. Cinderscapes chose to use the nether wastes music for its panorama music, it could have also chosen its own sound event.

**_If you want to use your own sound event, make sure you register it before adding!_**

## Via resourcepack

#### An example resourcepack
I have supplied y'all with [a resource pack](https://www.dropbox.com/s/or2hh8rhqrmilvi/Panorama%20Pack%20One.zip?dl=0) you can use as an example, you can examine it, or even copy it into your own! This is really not something you should use by itself though, as the music choices are awful (but that's just my opinion).

#### A written tutorial
In a resourcepack, to create a panorama, create a `panoramas.json` directly inside of assets/modid, where `sounds.json` also goes. `panoramas.json` follows the same format as `sounds.json`.
```groovy
{
 "minecraft:minecraft": {
  "name": "minecraft:minecraft",
  "panoramaId": "textures/gui/title/background/panorama",
  "musicId": "music.menu",
  "weight": 1
 }
}
```
`name` is the name of the panorama used in the config. It is recommended that the name of the panorama and the name inside the panorama are the same. `panoramaId` is the identifier of the textures used for the panorama, `musicId` (optional) is the identifier for the music to play (default being `music.menu`), `weight` (optional) is how often it is chosen (default being `1`).