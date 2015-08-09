To get you started, the following example file has been automatically generated from version 1.2.3. An up-to-date version can be found locally as `%LOCALAPPDATA%\Colossal Order\Cities_Skylines\Addons\Mods\AmbientSoundsTuner\Example.AmbientSoundsTuner.SoundPacks.xml` after you've started the game at least once after subscribing to the mod.

Note that most nodes are optional. The mod will automatically assign default values in case you leave them out. Booleans will be false, numbers will be 0 and strings and arrays will be empty.

You can also use the [YAML file structure](Example YAML file structure).

```xml
<?xml version="1.0" encoding="utf-8"?>
<SoundPacksFile xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" version="1">
  <SoundPacks>
    <SoundPack name="The name of your sound pack">
      <Ambients>
        <Ambient type="City" name="Some city sound">
          <AudioInfo>
            <Clip>CityClipFile.ogg</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>false</Is3D>
            <IsRandomTime>false</IsRandomTime>
            <Variations>
              <Variation>
                <Probability>50</Probability>
                <AudioInfo>
                  <Clip>SomeOtherClipFor50PercentChanceVariation.ogg</Clip>
                  <Volume>1</Volume>
                  <MaxVolume>1</MaxVolume>
                  <Pitch>1.5</Pitch>
                  <FadeLength>0</FadeLength>
                  <IsLoop>true</IsLoop>
                  <Is3D>false</Is3D>
                  <IsRandomTime>false</IsRandomTime>
                  <Variations />
                </AudioInfo>
              </Variation>
            </Variations>
          </AudioInfo>
        </Ambient>
      </Ambients>
      <Animals>
        <Animal type="Seagull" name="Some seagull sound">
          <AudioInfo>
            <Clip>SeagullClipFile.ogg</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0</FadeLength>
            <IsLoop>false</IsLoop>
            <Is3D>false</Is3D>
            <IsRandomTime>false</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Animal>
      </Animals>
      <Buildings>
        <Building type="Crematory" name="Some crematory sound">
          <AudioInfo>
            <Clip>CrematoryClipFile.ogg</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>false</Is3D>
            <IsRandomTime>false</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Building>
      </Buildings>
      <Vehicles>
        <Vehicle type="Ambulance Siren" name="Some ambulance siren sound">
          <AudioInfo>
            <Clip>AmbulanceSirenClipFile.ogg</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>false</Is3D>
            <IsRandomTime>false</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Vehicle>
      </Vehicles>
      <Miscs>
        <Misc type="Building Bulldoze Sound" name="Some bulldoze sound">
          <AudioInfo>
            <Clip>BulldozeClipFile.ogg</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0</FadeLength>
            <IsLoop>false</IsLoop>
            <Is3D>false</Is3D>
            <IsRandomTime>false</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Misc>
      </Miscs>
    </SoundPack>
  </SoundPacks>
</SoundPacksFile>
```