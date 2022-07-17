### Setup Guide

Setting up RBLXGrassModule is quite simple depending from where you got the code
***
**GitHub to Roblox**   
You insert the code into a ModuleScript and place it in ReplicatedStorage

**Roblox**   
https://www.roblox.com/library/10252675507/GrassModuleV1 | Then simply insert it into ReplicatedStorage

***
  
### What are Attributes, and how Do I Change them?  
Attributes are how you change multiple features of the blades of grass, You can change them in two methods  

**1. First method**  
Directly changing them from the module (This is not recommended)  

**2. Second method**  
You can edit the values within a script  
![image](https://user-images.githubusercontent.com/107811831/179381407-3a16ff39-237b-4807-ac76-0823e6997ba3.png)

***
Here is the list of Attributes (As of RBlXGrassModule v1)  

![image](https://user-images.githubusercontent.com/107811831/179381236-96a68dbd-c1d7-4190-9023-105583d1720d.png)  

Link to Attribute Documentation -> https://github.com/Loomqiuu/RBLXGrassModule/wiki/Attributes-Information

***
### How do you utilize RBLXGrassModule?  
RBLXGrassModule has three main functions that you can call within your scripts  

### 1. Initiate() 
Begins the module with all the information you inputted before initiation, Keep in mind that you can only run one routine and any further attempts to call Initiate() will result in this error message  
![image](https://user-images.githubusercontent.com/107811831/179382429-5913ecf8-c638-4110-b301-ecd08abe3000.png)
  
Also the concurrent script gets yielded until the grass is done spawning **(More Grass means a longer yielding times)**  

### 2. Cleanup()
Pauses the creation of new grass and deloads old grass if its out of range, once all the grass is gone it allows you to run another Initiate() function   

### 3.ForceCleanup()  
Removes all the grass instantly no matter the range, also allows Initiate() to be run again  

