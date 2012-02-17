For XCode 4 it is best to use the command line right now.

For a break down for the command line parameters you can check out a Stack Overflow [answer](http://stackoverflow.com/questions/3589247/how-do-the-mogenerator-parameters-work-which-can-i-send-via-xcode).

The basic command you need is:

```
$ mogenerator --model ~/code/iphoneApp/IphoneApp.xcdatamodeld/IphoneApp6.xcdatamodel
``` 

Please take note that the model is pointed to the current version of the model.