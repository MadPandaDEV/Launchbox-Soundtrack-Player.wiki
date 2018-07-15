[[https://github.com/MadPandaDEV/Launchbox-Soundtrack-Player/blob/master/Wiki/Images/Configuration.PNG|alt=Configuration Utility]]

## Soundtrack Folder 
This should point to the Directory that contains your Soundtracks.

The Structure is as follows:
` X:\SoundtrackFolder\Platform\Game Title\<your files> `

Example:
`D:\Soundtracks\Super Nintendo\Donkey Kong Country`

### Restrictions:
* Files need to be in MP3 Format (CBR or VBR)
* Illegal Characters need to be replaced with an underscore ("_")
* Game Titles ending in "." will have this removed as it would result in a Folder that can not exist in Windows.

## Backgrounds Folder 
This should point to the Directory that contains Fallback Backgrounds. 
These Backgrounds are used in case none are found using Launchbox.

## Soundtrack Player Executable
This should point to the executable of the Soundtrack Player.

## Autoplay first song

**Enabled:** When the Soundtrack Player starts up, it will automatically start playing the first song.

**Disabled:** Nothing.

## Use ID3 Tags
**Enabled:** The Soundtrack Player reads the ID3 Tags from your Mp3 Files and uses them in the format `TrackNumber - Title` 
or in the scenario that you have the ID3 Tags filled for multiple Discs (e.g. 1/2) it will show: `(Disc X) TrackNumber - Title`

**Disabled:** The Soundtrack Player uses the filename as Title in the format of `Filename` without extension.


## Description Scroll Text
**Enabled:** Scrolls the Description Text in the Soundtrack Player. 

**Disabled:** Description Text does not move (even if it is longer than what can be shown).

## Random Background
**Enabled:** Uses the internal Background Search Engine to find Backgrounds. 

**Disabled:** Uses the Launchbox provided Background.

## Switch Background every X seconds
**Enabled:** Switches the background every X seconds

**Disabled:** Does not Switch Backgrounds at all.

## Random Cover
**Enabled:** Uses the internal Cover Search Engine to find Covers. 

**Disabled:** Uses the Launchbox provided Cover.

## Selection Follows
**Enabled:** When you use "Next Track" or "Previous Track", the Selection of the current item is updated, and changes page.

**Disabled:** When you use "Next Track" or "Previous Track",the current item Selected is unaffected.

## Graphic & Input Manager
This Launches the [Graphic & Input Interface](https://github.com/MadPandaDEV/Launchbox-Soundtrack-Player/wiki/Graphics-&-Input) for the Soundtrack Player.