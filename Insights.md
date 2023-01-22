# Keynotes
I have had problems with Rstudio due to my M1 Macbook, further clarifications on solutions will be provided
The Docker was set up on Windows 10 Home. No problems occured so far. M1 laptop will be used for noting R projects.

# Problems Occured
1. Hyper-V was not on Windows 10 home. Docker was not able to initiate
2. The directory while setting docker up was set as ${PWD} at Windwos than $(pwd) at Mac
3. RAM allocation on windows caused extesnive usage of processor and computer slowness
# Problems Solutions
 1. The Hyper-v was installed by a package from Microsoft Package Manager. Then Hypver-v was enable through apps section on the control panel.Virtualization was enabled on the BIOS settings
2. Problems solved on directory specification of docker
3. I have optimized the program based on my needs of RAM on windows.
