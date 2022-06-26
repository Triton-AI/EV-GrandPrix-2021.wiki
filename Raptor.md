The following is an account of how I am able to successfully program the ECU, New Eagle Raptor.

The New Eagle Raptor is an industry-grade programmable ECU. More info [here](https://wiki.neweagle.net/index.php?title=GCM196#Data_Sheets).

##### My thoughts:
      So far from the looks of it, the choice of this ECU is a bit of overhead, especially because we are only
    running simple mapping from analog input to analog output to the electric motor controller. A simple and
    cheap microcontroller could have done this task. The microcontroller also gives immense control to the
    developer. I can see the advantage of using the Raptor if there were multiple systems interchanging 
    information to each other (hence for the rise of CAN protocol in 2004 after its invention in 1991). So 
    I can see the Raptor being necessary upon the stage of adding the plethora of sensors for the perception 
    stack.

### Getting started on Raptor-Dev
I read and followed the instructions [here](https://wiki.neweagle.net/index.php?title=Raptor-Dev) - under the _Getting Started_ section. Here is what I did.
* Watched this [video](https://youtu.be/0NUIJRQIrdM).
* Download Matlab. (additionally, enable the following tools)
    - Embedded Coder
    - MATLAB Coder
    - Simulink Coder
* Download Raptor Software (Raptor-Dev, Raptor-Cal, Raptor-CAN): [here](https://software.neweagle.net/downloads/)
* Raptor Configuration Editor (use the Windows search bar)
    - Select MathWorks Version to Raptor-Dev executable.

![Alt Text](https://github.com/jimenezjose/EV-GrandPrix-2021/blob/main/images/raptor/RaptorConfigurationEditor-Screenshot.png)

* New Eagle License Viewer (use the Windows search bar)
    - Enter Credentials

![Alt Text](https://github.com/jimenezjose/EV-GrandPrix-2021/blob/main/images/raptor/NewEagleLicenseViewer-Screenshot.png)

* Open Matlab
![Alt Text](https://github.com/jimenezjose/EV-GrandPrix-2021/blob/main/images/raptor/MATLAB-init-Screenshot.png)