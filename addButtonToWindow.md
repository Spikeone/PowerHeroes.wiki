# addButtonToWindow($strWindow, $strName, $strBtnColor, $iSizeX, $iSizeY, $iPosX, $iPosY, $strText, $iTextX, $iTextY, $strColor, $doOutline)
## $strWindow  
Name of the window the switchbutton is added to.  
  
## $strName  
Name of the button. It's important to use an unique name as this name is used for routing click events!   
   
## $strBtnColor  
If this parameter equals '"Transparent"' the button will not have any texture or text, otherwise the parameter is passed to the buildButton function.  
   
## $iSizeX  
This is the X-Size of the button.   
   
## $iSizeY  
This is the Y-Size of the button.  

## $iPosX   
This is the X-Position of the button.  
   
## $iPosY   
This is the Y-Position of the button.  
   
## $strText   
This is the text that is written on the button. The parameter is passed to the addText function.   
  
## $iTextX  
This is the X-Position of the Text. The parameter is passed to the addText function.   
   
## $iTextY  
This is the Y-Position of the Text. The parameter is passed to the addText function.   
   
## $strColor  
This is the color of the Text. The parameter is passed to the addText function.   
   
## $doOutline  
Should the text have an outline or not. The parameter is passed to the addText function.   
   
## Example Call   
```powershell
addButtonToWindow $strType "BTN_EDITOR_QUIT" "Red" 136 20 12 166 "Quit" 48 4 "Gold" $False
```   
   
## Result   
![](https://picload.org/image/rcicoiil/switchbutton.png)