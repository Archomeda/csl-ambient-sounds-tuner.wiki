Creating a sound pack is fairly easy. Just follow the following steps.

# Creating your mod
1. You have to [create a custom mod](http://www.skylineswiki.com/Modding_API) first. You only have to read the overview and the part on how to start a mod in order to get familiar with the folder and file structure.

2. Open your C# file that contains the class that implements `IUserMod`, here we call that class `YourSoundPackMod`.

3. Define the `Name` and `Description` to whatever you want.

4. Add the property `SoundPackFiles` to your class:
  ```csharp
  public IEnumerable<string> SoundPackFiles
  {
      get { return new[] { "YourSoundPackFile.xml" }; }
  }
  ```
  Here we have only one file. You can add as many files as you want, just be sure to put them between quotes and separate them with a comma. Having more files is currently a feature that is not really used, but it's possible that in the feature these files will be a 'proper sound pack'. So keep that in mind when creating these files.

5. If you've done all these steps, the file should look something like this (of course, names can differ):
  ```csharp
  using System.Collections.Generic;
  using ICities;

  namespace YourSoundPack
  {
      public class YourSoundPackMod : IUserMod
      {
          public string Name
          {
              get { return "YourSoundPack"; }
          }

          public string Description
          {
              get { return "This is the description of your sound pack"; }
          }

          public IEnumerable<string> SoundPackFiles
          {
              get { return new[] { "YourSoundPackFile.xml" }; }
          }
      }
  }
  ```
  That's all you have to do. You don't even have to have Visual Studio installed. You can put this file in the `Source` folder in the root folder of your mod (if you've read the Cities Skylines wiki you know what I'm referring to).

# Creating your XML file(s)
1. The mod is not finished yet! You have to define which sounds should have which audio files that you include in your sound pack mod.

2. Create and open your XML file and add the following structure:
  ```xml
  <?xml version="1.0" encoding="utf-8"?>
  <SoundPack name="YourSoundPackName" author="YourName" version="1">
      <Ambients>

      </Ambients>
      <Animals>

      </Animals>
      <Buildings>

      </Buildings>
      <Vehicles>

      </Vehicles>
      <Miscs>

      </Miscs>
  </SoundPack>
  ```
  Please **do not** change the version declaration in the `SoundPack` element. This is for internal use only to check for different version structures, just in case if the XML file structure changes at some point. The current version is 1.

3. As you can see, there are five categories, and it's clear what those categories are. In this tutorial, we want to add a custom sound for cows. Since the cow is an animal, this should be declared in the `Animals` section. For that, we add the following in `Animals`:
  ```xml
  <Animal type="Cow" name="Cow says moooooooooo">
      <AudioInfo>
          <Clip>Sounds/NotTotalyMoooooo.ogg</Clip>
          <Volume>1</Volume>
          <MaxVolume>2</MaxVolume>
          <Pitch>1</Pitch>
          <FadeLength>0.1</FadeLength>
          <IsLoop>false</IsLoop>
          <Is3D>false</Is3D>
          <IsRandomTime>false</IsRandomTime>
      </AudioInfo>
  </Animal>
  ```
  Most options should have a clear meaning. Keep in mind that if you do not explicitly declare an element, it will have a default value. For numbers, this is 0. For booleans, this is false. For lists, this is an empty list. Etc.

4. For more advanced configuration, please check the [documentation](Sound Pack XML documentation).

# Adding your sound files
1. First of all: **You must own copyright of the audio files or have explicit authorization of the original copyright holder to share it on the Steam Workshop**. If you fail to do so, it's your own fault if it gets reported and removed from the Steam Workshop.

2. If you are all clear, copy the files to whatever location you have defined in the XML file, as long as it's a relative path to the root folder of your mod.

# Package your mod and upload it
Seriously, this is something that you can find out yourself. The only thing that I note here (and you should really follow it), is that **you have to add Ambient Sounds Tuner as a dependency of your mod**.