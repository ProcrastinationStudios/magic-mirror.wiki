## Git
1. Download the latest Git for Windows Installer
    * http://gitforwindows.org/
2. Follow the installer and git setup steps
3. Once git has successfully installed, open the command prompt and type in the following commands
    `git config --global user.name "GITHUB_USERNAME"`
    `git config --global user.email "GITHUB_EMAIL"`

## Visual Studio (Community Edition) 2017
1. Install Visual Studio (community Edition) 2017 from their website
    * https://www.visualstudio.com/downloads/
2. Then C++ support will have to be added to Visual Studio
    * In Visual Studio go to Tools > Get Tools and Features
    * Select Desktop Development with C++
        *This will install all dependencies needed to use C++ on Visual Studio

## OpenCV
1. Download OpenCV version 3.3.1
    * https://opencv.org/releases.html
https://opencv.org/

2. Make a folder C:/OpenCV-3.3.1
3. Run the downloaded OpenCV executable then extract files to "C:\OpenCV-3.3.1"
4. Add C:\OpenCV-3.3.1\opencv\build\x64\vc14\bin to the Environment Variable PATH
5. Copy the code in  https://github.com/MicrocontrollersAndMore/OpenCV_3_Windows_10_Installation_Tutorial/blob/master/CannyStill.cpp
6. In Visual Studio, navigate to File > New > Project, and choose Visual C++ Empty Project
7. Right Click on Solution Explorer, choose Add -> New Item, and choose C++ File
8. Paste the CannyStill.cpp code in the empty C++ file.
9. Add an image named "image.jpg" in C:\Users\"YOUR_USER_NAME"\NEED TO FIND TH PATH THING
10. In the Visual Studio toolbar, verify that "Solution Configurations" is set to "Debug", then change "Solution Platforms" to "x64"
11. Then in Visual Studio, navigate to Project > (project name) Properties > Configuration Properties > VC++ Directories > Include Directories, add the include directory for your version of OpenCV, ex "C:\OpenCV-3.3.1\opencv\build\include"
12. Then navigate to Project > Properties > Configuration Properties > VC++ Directories > Library Directories:
add the library directory for your version of OpenCV, ex "C:\OpenCV-3.3.1\opencv\build\x64\vc14\lib"
13. If you currently **do not** have Windows 10 configured to allow viewing / editing of file extensions, go to: right-click on Start -> Control Panel -> View by: Large icons -> File Explorer Options -> View tab -> uncheck "Hide extensions for known file types"
14. Then Navigate to, Project -> Properties -> Configuration Properties -> Linker -> Input -> Additional Dependencies and add "opencv_world320d.lib", this is located C:\OpenCV-3.3.1\opencv\build\x64\vc14\lib
15.Run the program

_This guide was based off of https://github.com/MicrocontrollersAndMore/OpenCV_3_Windows_10_Installation_Tutorial_

## C++
http://www.cplusplus.com/

## CMAKE



## OpenGL
https://www.opengl.org/

## Boost(Asio, etc.)
http://www.boost.org/
http://www.boost.org/doc/libs/1_66_0/doc/html/boost_asio.html

## GLFW
http://www.glfw.org/

## Kinect SDK
https://developer.microsoft.com/en-us/windows/kinect/tools
https://msdn.microsoft.com/library/dn799271.aspx
https://andreasassetti.wordpress.com/2015/11/02/develop-a-game-using-unity3d-with-microsoft-kinect-v2/



and the standalone portal for telerehab uses:C#, UWP, MySQL
