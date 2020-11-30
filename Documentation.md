# How to use the library
A simple tutorial for how to use this neat tool!

## Via code
Somewhere in your mod initializer, have a line like this.
```java
Vistas.Panorama.addPanorama("minecraft:nether", new Identifier("textures/gui/title/background/panorama"), new SoundEvent(new Identifier("music.menu")));
// Or
Vistas.Panorama.addPanorama("minecraft:nether", new Identifier("textures/gui/title/background/panorama"), new MusicSound(new SoundEvent(new Identifier("music.menu")), 20, 600, true));
```
The first string being the name in which config uses, the second identifier being which panorama to choose, and the third being what music to play.
**_If you want to use your own sound event, make sure you register it before adding!_**

#### Using the weight method

```java
Panorama.addPanoramaWithWeight("minecraft:nether", new Identifier("textures/gui/title/background/panorama"), new SoundEvent(new Identifier("music.menu")), 3);
```
Makes something equivalent to,
```java
Panorama.addPanorama("minecraft:nether_0", new Identifier("textures/gui/title/background/panorama"), new SoundEvent(new Identifier("music.menu")));
Panorama.addPanorama("minecraft:nether_1", new Identifier("textures/gui/title/background/panorama"), new SoundEvent(new Identifier("music.menu")));
Panorama.addPanorama("minecraft:nether_2", new Identifier("textures/gui/title/background/panorama"), new SoundEvent(new Identifier("music.menu")));
```

## Via resourcepack
**Coming Soon...**