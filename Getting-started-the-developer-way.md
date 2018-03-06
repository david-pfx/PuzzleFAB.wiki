1. Install Visual Studio. https://www.visualstudio.com/downloads/.
Any recent version should do, but the project is for VS 2015.

1. Install Unity. https://unity3d.com/get-unity/download/archive.
Any recent version should do, but the project was built with Version 2017.3. 
The free version is fine.

1. Download the Puzzlang project and unzip it somwhere. 
Alternatively, clone the Git repository into a directory of your choice.

1. Start Visual Studio and open the solution. 
Choose Debug or Release and then build. 
The build creates two DLLs that it copies into the UnityPlayer subdirectory.
Run the test suite (if you wish) by selecting Run All Tests.

1. Start Unity and open the Puzzlang/UnityPlayer subdirectory. 
The first time you do this, Unity will create a Library directory and perform some initialisation. 
The project will automatically build. Check there are no errors.

1. Open the Main Scene and run the default game in the Editor.
Select a different game and run that.
Select or skip a level.

1. Build a standalone player for a platform of your choice, and run that.
Enjoy.

1. Add your own games. Just drop the text file into the Games directory.

1. Build a standalone player with your game and give it to someone else to enjoy.