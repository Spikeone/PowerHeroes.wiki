To create a new window you may use showWindow. That function is used to build windows, refresh the window, add buttons.   
   
# buildWindow($iSizeX, $iSizeY, $iPosX, $iPosY, $strWindow)   
## $iSizeX   
This is the windows X-Size.  
## $iSizeY   
This is the windows Y-Size.  
## $iPosX   
This is the position of the window. NOTE: If SizeX + PosX > 480, the function will abort!     
## $iPosY   
This is the position of the window. NOTE: If SizeY + PosY > 270, the function will abort!   
## $strWindow   
Thats the name of the control. You may not use the same window name multiple times as such errors are not checked!   
## Example Call   
```powershell
buildWindow 160 200 160 35 "WND_CREDITS"
```   
## Result   
![](https://picload.org/image/rcilidol/simplewindow.png)