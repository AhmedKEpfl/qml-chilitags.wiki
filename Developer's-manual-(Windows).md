* Install Visual Studio 2015 (this has been done with 2015 version, I don't know whether it is different for older versions). I did the download from dreamspark.epfl.ch. This is possible because I am an epfl student.
* Try to install Open CV and build programs with it in Visual Studio. I followed this video tutorial for that: https://www.youtube.com/watch?v=JrIpAztWv1Q&feature=iv&src_vid=ScAPinibluA&annotation_id=annotation_4234877967. I wasn't able to run programs with this procedure because it seems my computer is missing some "DLL" files, namely 'MSVCP120D.dll'.
* Download and install cmake: https://cmake.org/download/
* Clone the chilitags project on your windows PC: https://github.com/chili-epfl/chilitags , create a build/ folder there
* Run Cmake: https://cmake.org/runningcmake/ , to generate the makefile and configuration files
* Open the makefile project in VisualStudio, and build it (tell visual studio to generate both lib and dll files (one by one), as Kshitij mentioned in his email)
* Download and install Qt and QtCreator for windows (for the latest visual studio): http://www.qt.io/download-open-source/#section-2
* Clone and open your qml-chilitags project in qtcreator (remember those project settings we had to change to make it run?), and run it!
* We need to see if qtcreator generates an .exe file with all the dependencies inside, or we need a proper application installer...