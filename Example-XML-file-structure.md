To get you started, the following example file has been automatically generated from version 1.2.10. This example file shows the default game configuration and should help you getting an idea of how the game treats the sounds. An up-to-date version can be found locally as `%LOCALAPPDATA%\Colossal Order\Cities_Skylines\Addons\Mods\AmbientSoundsTuner\Example.AmbientSoundsTuner.SoundPacks.xml` after you've started a game at least once after subscribing to the mod.

**Note** that if you decide to use this as a base for your sound pack, you shouldn't forget to remove *all* unused sounds. Otherwise you might get an error upon loading because the file "NOFILE" cannot be found. Also note that most nodes are optional. The mod will automatically assign default values in case you leave them out. Booleans will be false, numbers will be 0 and strings and arrays will be empty.

You can also use the [YAML file structure](Example YAML file structure).

```xml
<?xml version="1.0" encoding="utf-8"?>
<SoundPacksFile xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" version="2">
  <SoundPacks>
    <SoundPack name="Default">
      <Ambients>
        <Ambient type="Agricultural" name="Ambient Agricultural">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>1</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>false</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Ambient>
        <Ambient type="City" name="Ambient City">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>1</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>false</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Ambient>
        <Ambient type="Forest" name="Ambient Forest">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>1</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>false</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Ambient>
        <Ambient type="Industrial" name="Ambient Industrial">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>1</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>false</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Ambient>
        <Ambient type="Plaza" name="Ambient Plaza">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>1</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>false</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Ambient>
        <Ambient type="Sea" name="Ambient Sea">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>1</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>false</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Ambient>
        <Ambient type="Stream" name="Ambient Stream">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>1</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>false</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Ambient>
        <Ambient type="Suburban" name="Ambient Suburban">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>1</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>false</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Ambient>
        <Ambient type="World" name="Ambient World">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>1</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>false</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Ambient>
      </Ambients>
      <AmbientsNight>
        <AmbientNight type="Agricultural" name="Ambient Agricultural Night">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>1</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>false</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </AmbientNight>
        <AmbientNight type="City" name="Ambient City Night">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>1</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>false</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </AmbientNight>
        <AmbientNight type="Forest" name="Ambient Forest Night">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>1</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>false</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </AmbientNight>
        <AmbientNight type="Leisure" name="Ambient Leisure Night">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>1</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>false</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </AmbientNight>
        <AmbientNight type="Suburban" name="Ambient Suburban Night">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>1</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>false</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </AmbientNight>
        <AmbientNight type="Tourist" name="Ambient Tourist Night">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>1</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>false</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </AmbientNight>
      </AmbientsNight>
      <Animals>
        <Animal type="Cow" name="Cow">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>false</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>false</IsRandomTime>
            <Variations>
              <Variation>
                <Probability>33</Probability>
                <AudioInfo>
                  <Clip>NOFILE</Clip>
                  <Volume>1</Volume>
                  <MaxVolume>1</MaxVolume>
                  <Pitch>1</Pitch>
                  <FadeLength>0.5</FadeLength>
                  <IsLoop>false</IsLoop>
                  <Is3D>true</Is3D>
                  <IsRandomTime>false</IsRandomTime>
                  <Variations />
                </AudioInfo>
              </Variation>
              <Variation>
                <Probability>33</Probability>
                <AudioInfo>
                  <Clip>NOFILE</Clip>
                  <Volume>1</Volume>
                  <MaxVolume>1</MaxVolume>
                  <Pitch>1</Pitch>
                  <FadeLength>0.5</FadeLength>
                  <IsLoop>false</IsLoop>
                  <Is3D>true</Is3D>
                  <IsRandomTime>false</IsRandomTime>
                  <Variations />
                </AudioInfo>
              </Variation>
            </Variations>
          </AudioInfo>
        </Animal>
        <Animal type="Pig" name="Pig">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>false</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>false</IsRandomTime>
            <Variations>
              <Variation>
                <Probability>33</Probability>
                <AudioInfo>
                  <Clip>NOFILE</Clip>
                  <Volume>1</Volume>
                  <MaxVolume>1</MaxVolume>
                  <Pitch>1</Pitch>
                  <FadeLength>0.5</FadeLength>
                  <IsLoop>false</IsLoop>
                  <Is3D>true</Is3D>
                  <IsRandomTime>false</IsRandomTime>
                  <Variations />
                </AudioInfo>
              </Variation>
              <Variation>
                <Probability>33</Probability>
                <AudioInfo>
                  <Clip>NOFILE</Clip>
                  <Volume>1</Volume>
                  <MaxVolume>1</MaxVolume>
                  <Pitch>1</Pitch>
                  <FadeLength>0.5</FadeLength>
                  <IsLoop>false</IsLoop>
                  <Is3D>true</Is3D>
                  <IsRandomTime>false</IsRandomTime>
                  <Variations />
                </AudioInfo>
              </Variation>
            </Variations>
          </AudioInfo>
        </Animal>
        <Animal type="Seagull" name="Seagull">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>false</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>false</IsRandomTime>
            <Variations>
              <Variation>
                <Probability>25</Probability>
                <AudioInfo>
                  <Clip>NOFILE</Clip>
                  <Volume>1</Volume>
                  <MaxVolume>1</MaxVolume>
                  <Pitch>1</Pitch>
                  <FadeLength>0.5</FadeLength>
                  <IsLoop>false</IsLoop>
                  <Is3D>true</Is3D>
                  <IsRandomTime>false</IsRandomTime>
                  <Variations />
                </AudioInfo>
              </Variation>
              <Variation>
                <Probability>25</Probability>
                <AudioInfo>
                  <Clip>NOFILE</Clip>
                  <Volume>1</Volume>
                  <MaxVolume>1</MaxVolume>
                  <Pitch>1</Pitch>
                  <FadeLength>0.5</FadeLength>
                  <IsLoop>false</IsLoop>
                  <Is3D>true</Is3D>
                  <IsRandomTime>false</IsRandomTime>
                  <Variations />
                </AudioInfo>
              </Variation>
              <Variation>
                <Probability>25</Probability>
                <AudioInfo>
                  <Clip>NOFILE</Clip>
                  <Volume>1</Volume>
                  <MaxVolume>1</MaxVolume>
                  <Pitch>1</Pitch>
                  <FadeLength>0.5</FadeLength>
                  <IsLoop>false</IsLoop>
                  <Is3D>true</Is3D>
                  <IsRandomTime>false</IsRandomTime>
                  <Variations />
                </AudioInfo>
              </Variation>
            </Variations>
          </AudioInfo>
        </Animal>
      </Animals>
      <Buildings>
        <Building type="Advanced Wind Turbine" name="Building Advanced Wind Turbine">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Building>
        <Building type="Coal Power Plant" name="Building Power Plant Large">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Building>
        <Building type="Fusion Power Plant" name="Building Electric">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>4</Volume>
            <MaxVolume>4</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Building>
        <Building type="Dam Power House" name="Building Hydro Power Plant">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Building>
        <Building type="Combustion Plant" name="Building Incineration Plant">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Building>
        <Building type="Nuclear Power Plant" name="Building Nuclear Power Plant">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Building>
        <Building type="Oil Power Plant" name="Building Power Plant Large">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Building>
        <Building type="Building Power Plant Small" name="Building Power Plant Small">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Building>
        <Building type="Solar Power Plant" name="Building Solar Plant">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Building>
        <Building type="Water Outlet" name="Building Water Outlet">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Building>
        <Building type="Water Intake" name="Building Water Intake">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Building>
        <Building type="Water Treatment Plant" name="Building Water Outlet">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Building>
        <Building type="Wind Turbine" name="Building Wind Turbine">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Building>
        <Building type="Cemetery" name="Building Cemetary">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Building>
        <Building type="Crematory" name="Building Crematory">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Building>
        <Building type="Elementary School" name="Building Elementary School">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Building>
        <Building type="Building Fire Station" name="Building Fire Station">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Building>
        <Building type="High School" name="Building High School">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Building>
        <Building type="Building Hospital" name="Building Hospital">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Building>
        <Building type="Building Police Station" name="Building Police Station">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Building>
        <Building type="University" name="Building University">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Building>
        <Building type="Building Airport" name="Building Airport">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Building>
        <Building type="Building Bus Depot" name="Building Bus Depot">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Building>
        <Building type="Building Harbor" name="Building Harbor">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Building>
        <Building type="Building Metro Station" name="Building Metro Station">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Building>
        <Building type="Building Train Station" name="Building Train Station">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Building>
        <Building type="Casino" name="Building Casino">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Building>
        <Building type="Zoo" name="Building Zoo">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Building>
        <Building type="Building Commercial" name="Building Commercial">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Building>
        <Building type="Building Industrial" name="Building Industrial">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>0.5</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Building>
        <Building type="On Fire" name="Fire">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Building>
        <Building type="On Upgrade" name="Building Level Up">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>0.25</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.1</FadeLength>
            <IsLoop>false</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>false</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Building>
      </Buildings>
      <Vehicles>
        <Vehicle type="Aircraft Sound" name="Aircraft Engine">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>0.5</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Vehicle>
        <Vehicle type="Large Car Sound" name="Car Engine Large">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1.5</Volume>
            <MaxVolume>1.5</MaxVolume>
            <Pitch>0.5</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Vehicle>
        <Vehicle type="Metro Movement" name="Metro Movement">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>0.5</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Vehicle>
        <Vehicle type="Small Car Sound" name="Car Engine Small">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1.5</Volume>
            <MaxVolume>1.5</MaxVolume>
            <Pitch>0.5</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Vehicle>
        <Vehicle type="Scooter Sound" name="Car Engine Small">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1.5</Volume>
            <MaxVolume>1.5</MaxVolume>
            <Pitch>0.5</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Vehicle>
        <Vehicle type="Train Movement" name="Train Movement">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>0.5</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Vehicle>
        <Vehicle type="Ambulance Siren" name="Siren Ambulance">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Vehicle>
        <Vehicle type="Fire Truck Siren" name="Siren Fire Truck">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>3</Volume>
            <MaxVolume>3</MaxVolume>
            <Pitch>0.8</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Vehicle>
        <Vehicle type="Police Car Siren" name="Siren Ambulance">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.5</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>true</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Vehicle>
        <Vehicle type="Transport Arrive" name="Transport Arrive">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.1</FadeLength>
            <IsLoop>false</IsLoop>
            <Is3D>true</Is3D>
            <IsRandomTime>false</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Vehicle>
      </Vehicles>
      <Miscs>
        <Misc type="Building Bulldoze Sound" name="Building Bulldoze">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.1</FadeLength>
            <IsLoop>false</IsLoop>
            <Is3D>false</Is3D>
            <IsRandomTime>false</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Misc>
        <Misc type="Prop Bulldoze Sound" name="Prop Bulldoze">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.1</FadeLength>
            <IsLoop>false</IsLoop>
            <Is3D>false</Is3D>
            <IsRandomTime>false</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Misc>
        <Misc type="Road Bulldoze Sound" name="Road Bulldoze">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.1</FadeLength>
            <IsLoop>false</IsLoop>
            <Is3D>false</Is3D>
            <IsRandomTime>false</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Misc>
        <Misc type="Building Placement Sound" name="Building Placement">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.1</FadeLength>
            <IsLoop>false</IsLoop>
            <Is3D>false</Is3D>
            <IsRandomTime>false</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Misc>
        <Misc type="Prop Placement Sound" name="Prop Placement">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.1</FadeLength>
            <IsLoop>false</IsLoop>
            <Is3D>false</Is3D>
            <IsRandomTime>false</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Misc>
        <Misc type="Road Placement Sound" name="Road Placement">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.1</FadeLength>
            <IsLoop>false</IsLoop>
            <Is3D>false</Is3D>
            <IsRandomTime>false</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Misc>
        <Misc type="Road Draw Sound" name="Road Draw">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.1</FadeLength>
            <IsLoop>true</IsLoop>
            <Is3D>false</Is3D>
            <IsRandomTime>false</IsRandomTime>
            <Variations />
          </AudioInfo>
        </Misc>
        <Misc type="Zone Fill Sound" name="Zone Fill">
          <AudioInfo>
            <Clip>NOFILE</Clip>
            <Volume>1</Volume>
            <MaxVolume>1</MaxVolume>
            <Pitch>1</Pitch>
            <FadeLength>0.1</FadeLength>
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