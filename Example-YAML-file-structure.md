To get you started, the following example file has been automatically generated from version 1.2.3. An up-to-date version can be found locally as `%LOCALAPPDATA%\Colossal Order\Cities_Skylines\Addons\Mods\AmbientSoundsTuner\Example.AmbientSoundsTuner.SoundPacks.yml` after you've started the game at least once after subscribing to the mod.

Note that most nodes are optional. The mod will automatically assign default values in case you leave them out. Booleans will be false, numbers will be 0 and strings and arrays will be empty.

You can also use the [XML file structure](Example XML file structure).

```yaml
ConfigVersion: 1
SoundPacks:
- Name: The name of your sound pack
  Ambients:
  - Type: City
    Name: Some city sound
    AudioInfo:
      Clip: CityClipFile.ogg
      Volume: 1
      MaxVolume: 1
      Pitch: 1
      FadeLength: 0
      IsLoop: true
      Is3D: false
      IsRandomTime: false
      Variations:
      - Probability: 50
        AudioInfo:
          Clip: SomeOtherClipFor50PercentChanceVariation.ogg
          Volume: 1
          MaxVolume: 1
          Pitch: 1.5
          FadeLength: 0
          IsLoop: true
          Is3D: false
          IsRandomTime: false
          Variations: []
  Animals:
  - Type: Seagull
    Name: Some seagull sound
    AudioInfo:
      Clip: SeagullClipFile.ogg
      Volume: 1
      MaxVolume: 1
      Pitch: 1
      FadeLength: 0
      IsLoop: false
      Is3D: false
      IsRandomTime: false
      Variations: []
  Buildings:
  - Type: Crematory
    Name: Some crematory sound
    AudioInfo:
      Clip: CrematoryClipFile.ogg
      Volume: 1
      MaxVolume: 1
      Pitch: 1
      FadeLength: 0
      IsLoop: true
      Is3D: false
      IsRandomTime: false
      Variations: []
  Vehicles:
  - Type: Ambulance Siren
    Name: Some ambulance siren sound
    AudioInfo:
      Clip: AmbulanceSirenClipFile.ogg
      Volume: 1
      MaxVolume: 1
      Pitch: 1
      FadeLength: 0
      IsLoop: true
      Is3D: false
      IsRandomTime: false
      Variations: []
  Miscs:
  - Type: Building Bulldoze Sound
    Name: Some bulldoze sound
    AudioInfo:
      Clip: BulldozeClipFile.ogg
      Volume: 1
      MaxVolume: 1
      Pitch: 1
      FadeLength: 0
      IsLoop: false
      Is3D: false
      IsRandomTime: false
      Variations: []
```