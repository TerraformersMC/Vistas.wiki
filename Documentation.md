## Via resourcepack

#### An example resourcepack
I have supplied y'all with [a resource pack](https://www.dropbox.com/s/v8t2ji2mm0vclz3/Panorama%20Pack%20One.zip?dl=0) you can use as an example, you can examine it, or even copy it into your own! This is really not something you should use by itself though, as the music choices are awful (but that's just my opinion).

#### A written tutorial
In a resourcepack, to create a panorama, create a `panoramas.json` directly inside of `assets/modid`, where `sounds.json` also goes. `panoramas.json` follows the same format as `sounds.json`. Anything with `(optional)` has the default already set in this example.
```groovy
{
// The name of the panorama (not locally used)
 "default": {
  // The name used for config.
  "name": "Minecraft",

  // The identifier of the textures to show.
  "panoramaId": "textures/gui/title/background/panorama",

  // The identifier of the music it plays. (optional)
  "musicId": "music.menu",

  // The movement settings (optional)
  "movementSettings": {
   // Does it move? (optional)
   "frozen": false,

   // How much to add to X. (optional)
   "addedX": 0.0,

   // How much to add to Y. (optional)
   "addedY": 0.0,

   // How fast it moves (compared to normal). (optional)
   "speedMultiplier": 1.0,

   // Move woozily. (optional)
   "woozy": false
  },

  // How much this one is picked. (optional)
  "weight": 1
 }
}
```
Or use a music sound instead of an identifier. **Don't use both**
```groovy
{
 "default": {
  "name": "Minecraft",
  "panoramaId": "textures/gui/title/background/panorama",

  // The music sound. (optional)
  "musicSound": {
   // The identifier of what music to play. (optional)
   "sound": "music.menu",

   // The minimum time to wait before it plays (in ticks). (optional)
   "min_delay": 20,

   // The maximum time to wait before it plays (in ticks). (optional)
   "max_delay": 600,

   // When this music is supposed to play, cut off the old music and play this one?. (optional)
   "replace_current_music": false
  },

  "weight": 1
 }
}
```


## Via code
Somewhere in your mod initializer, have something like this (variables are used for space and clarity). And let's use Cinderscapes as an example.

### Making a new panorama
#### The movement settings
```java

// The Movement Settings

// Does the panorama move?
boolean frozen = false;

// How much to add on the X axis
float addedX = 0.0F;

// How much to add on the Y axis
float addedY = 0.0F;

// How fast it moves (compared to normal)
float speedMultiplier = 1.0F;

// Move woozily
boolean woozy = false;

MovementSettings panoramaMovementSettings = new MovementSettings(frozen, addedX, addedY, speedMultiplier, woozy);
```

#### The panorama

```java
// The name that the config uses to show this panorama.
String panoramaName = "cinderscapes:panorama";

// The identifier of the panorama textures.
Identifier panoramaBackgroundId = new Identifier("cinderscapes", "textures/panorama/nether");

// The sound event that the music plays (can also be a MusicSound).
SoundEvent panoramaMusic = new SoundEvent(new Identifier("music.nether.nether_wastes"));

// How much the panorama is chosen
int weight = 1;

Panorama panorama = new Panorama(panoramaName, panoramaBackgroundId, panoramaMusic, panoramaMovementSettings, weight);
```

### Adding it to the list

```java
Panorama.addBuiltInPanorama(panorama);
```