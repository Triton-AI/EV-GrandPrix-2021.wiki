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
* Download Matlab **2021b**. (additionally, enable the following tools)
    - MATLAB
    - Simulink
    - Embedded Coder
    - MATLAB Coder
    - Simulink Coder
    - Stateflow
![image](https://user-images.githubusercontent.com/25737656/180600399-512cd323-7727-4f28-aa25-d51d12415b58.png)

* Download Raptor Software (Raptor-Dev, Raptor-Cal, Raptor-CAN): [here](https://software.neweagle.net/downloads/)
![image](https://user-images.githubusercontent.com/25737656/180600873-c8341aa1-3cfd-4265-92db-9b9d45b975e0.png)

* Raptor Configuration Editor (use the Windows search bar)
    - Select MathWorks Version to Raptor-Dev executable.

![image](https://user-images.githubusercontent.com/25737656/180664095-1f0d0b83-5de6-4fa6-81bc-7db815780114.png)

![Alt Text](https://github.com/Triton-AI/EV-GrandPrix-2021/blob/main/images/raptor/NewEagleLicenseViewer-Screenshot.png)

* New Eagle License Viewer (use the Windows search bar)
    - Enter Credentials

![image](https://user-images.githubusercontent.com/25737656/180664613-f0259e88-15b4-4d76-b277-54c55f6ec416.png)

Download [HighTec Compiler](https://drive.google.com/file/d/1QBq-luOPl0e0_sFughlYD5LfPS_uCjoB/view?usp=sharing). Contact New Eagle for software access to the compiler.

### Create your first Simulink model using Raptor-Dev.
* Open Matlab
    - The Raptor-Dev software should automatically initialize at start-up.

![image](https://user-images.githubusercontent.com/25737656/180664632-b50d11d8-0caf-4c9a-b0bf-c61de6cd0ebe.png)

* For completeness here is the referenced [Getting Started Guide](TODO).
* Execute `>> raptor_create_project('Hello_World')`
* When prompted to select ECU target, select `GCM-1793-196-1503`

![Alt Text](https://github.com/jimenezjose/EV-GrandPrix-2021/blob/main/images/raptor/FirstSimulinkModel-Screenshot.png)

* Congratulations on getting your workspace setup! Happy Hacking.
 
* [Training Videos](https://urldefense.proofpoint.com/v2/url?u=https-3A__wiki.neweagle.net_index.php-3Ftitle-3DRaptor-2DTraining-23Training-5FVideos&d=DwMGaQ&c=-35OiAkTchMrZOngvJPOeA&r=noiQCX4aAjw_K2MOoagOrA&m=JesoMRURkOrMXzQL7hEaajwkLk5NfjwmRLpjwpASRLg&s=MURNxgucKKLrV7W4eKAe0SC34THAkNvDQeXVsMXYYTM&e=)
> I'd suggest starting from Video 5.