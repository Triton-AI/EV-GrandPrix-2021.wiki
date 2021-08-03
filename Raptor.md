The following is an account of how I am able to successfully program the ECU - Raptor.

The New Eagle Raptor is an industry-grade programmable ECU. The advantage of using this ECU is that the developer does not need to understand the details of the internal hardware to program it. More info is on the _Raptor-Platoform_ home page [here](https://wiki.neweagle.net/index.php?title=Raptor-Platform). 

##### My thoughts:
        So far from the looks of it, the choice of this ECU is a bit of overhead, especially because we are only
    running simple mapping from analog input to analog output to the electric motor controller. A simple and
    cheap microcontroller could have done this task. The microcontroller also gives immense control to the
    developer. I can see the advantage of using the Raptor if there were multiple systems interchanging 
    information to each other (hence for the rise of CAN protocol in 2004 after its invention in 1991). So 
    I can see the Raptor being necessary upon the stage of adding the plethora of sensors for the perception 
    stack.