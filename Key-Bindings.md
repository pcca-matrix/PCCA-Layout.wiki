**Key Bindings for menu and edit mode**

At the begining of the layout.nut file you can change the keys binding according to your needs.

**The default is set for keyboard and xbox 360 controller (Xinput).**

```
controls.Right <- ["Joy0 Right", "Right"]; // move right

controls.Left  <- ["Joy0 Left", "Left"]; // move left

controls.Up    <- ["Joy0 Up", "Up"]; // move up

controls.Down  <- ["Joy0 Down", "Down"]; // move down

controls.HC    <- ["Joy0 Button5", "H"];  // centers the media horizontally in the screen

controls.VC    <- ["Joy0 Button4", "V"]; // centers the media vertically in the screen

controls.PL <- ["Joy0 Button12", "P"]; // 3D rotate X axis+

controls.PR <- ["Joy0 Button13", "M"]; // 3D rotate Y axis+

controls.ML <- ["Joy0 Button10", "O"]; // 3D rotate X axis-

controls.MR <- ["Joy0 Button11", "L"]; // 3D rotate Y axis-

if( my_config["JoyType"]  == "Dinput"){ // directinput controller

    controls.C     <- ["Joy0 Button7", "Add"]; // rotate clockwise
    
    controls.CW    <- ["Joy0 Button6", "Subtract"]; // rotate counterclockwise
    
    controls.ZWP   <- ["Joy0 Zpos", "Numpad7"]; // zoom width +
    
    controls.ZWM   <- ["Joy0 Zneg", "Numpad9"]; // zoom width -
    
    controls.ZHP   <- ["Joy0 Rneg", "Numpad1"]; // zoom height +
    
    controls.ZHM   <- ["Joy0 Rpos", "Numpad3"]; // zoom height -

}else{ // xinput controller (xbox 360, xbox one)

    controls.C     <- ["Joy0 Zneg", "Add"]; // rotate clockwise
    
    controls.CW    <- ["Joy0 Zpos", "Subtract"]; // rotate counterclockwise
    
    controls.ZWP   <- ["Joy0 Upos", "Numpad7"]; // zoom width + 
    
    controls.ZWM   <- ["Joy0 Uneg", "Numpad9"]; // zoom width -
    
    controls.ZHP   <- ["Joy0 Vneg", "Numpad1"]; // zoom height +
    
    controls.ZHM   <- ["Joy0 Vpos", "Numpad3"]; // zoom height -
}
```
