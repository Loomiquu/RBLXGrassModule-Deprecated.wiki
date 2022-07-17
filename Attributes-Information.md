### 1. BladesToSpawn  
Determines how many blades you want to spawn (Keep in mind that the value cannot go above or below your value)

### 2. TopColor  
Determines the top part of the grass' color  

### 3. BottomColor  
Determines the bottom part of the grass' color  

### 4. TopWidth  
Determines the width of the top part of the blade  

### 5. BottomWidth  
Determines the width of the bottom part of the blade  

### 6.Height  
Determines the height of the blade of grass  

### 7. RaycastY  
Determines the y Position of the Raycast (Offset to the HumanoidRootPart)  

### 8. FrontValue  
Determines how far the grass is allowed to spawn from the HumanoidRootPart's Z axis. **(It's recommendable to keep it below/around your Despawn Distance)**   

### 9. SideValue  
Determines how far the grass is allowed to spawn from the HumanoidRootPart's X axis. **(It's recommendable to keep it below/around your Despawn Distance)**  

### 10. DespawnDistance  
Determines the max distance grass is allowed to stay before being despawned and recycled in a new locale relative to the HumanoidRootPart's location  

### 11. GrassIDistance  
Determines the max distance the Player can interact with the grass. **(Keep in mind that higher values can cause performance issues as more stuff is being interacted with)**  

### 12. SleepDistance  
Determines the max distance that grass can interact, if its out of the max distance the grass will be idle and will stay stagnant until the player is close enough

### 13. EasingStyle  
Determines the EasingStyle the grass will use for the tween once it reverts to its OriginalPosition 

### 14. yOffset  
Determines how much further the y Position, to prevent floating blades of grass after the raycast check. **(Always keep it above 0, Negative values cause floating blades)**

### 15. StatusMessageEnabled  
Determines if you'll get output messages once you run Cleanup() or ForceCleanup()  
These are the Status Messages  
![image](https://user-images.githubusercontent.com/107811831/179381568-1bf4b3d6-544f-48d9-9f37-65e13c6fb985.png) 

### 16. GrassCurveNum  
Determines how much the grass is allowed to move downwards/curve away from the original position  

GrassCurveNum Value of 10  
![image](https://user-images.githubusercontent.com/107811831/179382079-d19bd563-2566-4d5a-8516-d3f53b4f5b29.png)  

GrassCurveNum of 0  
![image](https://user-images.githubusercontent.com/107811831/179382090-9b6e57ee-0755-40f8-ba2e-d745fa9bf0bb.png)
