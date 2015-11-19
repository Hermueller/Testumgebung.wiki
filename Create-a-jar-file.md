Project Structure -> Artifacts -> Create new Artifact(+) -> Select JAR and from Modules with Dependencies
Select your target Directory and the jar name
Add a directory named META-INF. Add to this Directory a File called MANIFEST.MF

The MANIFEST.MF should have this pattern:

Manifest-Version: 1.0
Main-Class: at.htl.remotecontrol.gui.main.teacher.StudentGui

Then click ok.

To create or update the jar go to Build -> Build Artifacts select your Artifact and your jar has been created