The majority of the options is set in the pcca settings menu.

Main layout option is in Attract Mode's general options "Option -> Display Menu Options -> Layout -> pcca" (these options are global for all systems using pcca , you don't need to set for each system.)


# Main Options list

* Special Artwork -> Enable or disable the special artwork (if No, special is disabled globally), options="Yes, No", default = "Yes"

* Screensaver Timer -> Amount of time in secs to wait before starting the screensaver. (0 to disable), options="", default="55"

* Extra Artworks Key, Choose the key to initiate the extra artworks overlay", options="custom1,custom2,custom3,custom4,custom5,custom6,none", default="custom2"

* Settings/Edit Key, Choose the key to initiate settings/edit function(HyperTheme Like), options="custom1,custom2,custom3,custom4,custom5,custom6,none", default="custom4"

* Gamepad library, Choose the gamedpad library to use for the edit theme function, options="Xinput,Dinput", default="Xinput"

* HD theme resolution, Choose the resolution you want when creating new theme ex : (1920x1080)", options="", default="1920x1080"

* Media Path, Path of HyperSpin media, if empty, media is considered inside the layout Media folder", options="" default=""

* Low GPU", 'Yes' = Low GPU (Intel HD,.. less backgrounds transition), 'No' = Recent GPU", options="Yes, No", default="No"

* Interface Language, Preferred User Language, options="Fr, En", default="En"

* Global Stats, Enable or disable the main menu stats system, options="Yes, No", default = "Yes"

* Search Key, Choose the key to initiate a search, options="custom1,custom2,custom3,custom4,custom5,custom6,none", default="custom1"

* Search Results, Choose the search method, options="show_results,next_match", default="show_results"

* Keyboard Layout, Choose the keyboard layout, options="qwerty,azerty,alpha", default="alpha"

**Not Used on public beta**

* Scraper User name, PCCA Scraper user name, options="", default="test"

* Scraper password, PCCA Scraper password, options="", default="test"

* Scraper Region, PCCA Scraper prefered region, options="", default="Europe"

* Scraper Country, PCCA Scraper prefered country, options="", default="France"

* Scraper Language, PCCA Scraper prefered language, options="", default="Fr";

# PCCA settings Menu

By binding a key to the Settings/Edit you can access the pcca settings menu.

Use the Up,Down,Select keys on the keyboard / joystick to navigate.

As you navigate in a menu, you can move to another menu item by selecting it with the select key. 

The menu contains differents options depending if you are in the main menu or in system menu.


## Menu  

* ### Theme
    All options set under this section are related to the theme we are on.
    
    All these options will be written in the theme.xml file when you exit the menu.
    
    - **Artworks**
        - Artwork (1,2,3,4,5,6)
            - pos/size/rotate
               
                _By selecting this item you can move/zoom/rotate the selected artwork. (see key Binding)_
            
            - Keep Aspect
            
                _Keep artwork aspect ratio yes/no_
            
            - Animation
            
                _Select an animation you want for this artwork or none_
            
            - Rest
                     
                _Select a resting animation or none_
                
                _Resting animation start after the main animation finish_ 
            
            - Start
            
                _Choose the position you want the artwork start his animation._
            
            - Time
                
                _Set the time the animation takes to run (in seconde)._
                
            - Delay
                
                _Set the delay before the animation start (in seconde)._
            
            - Z-Order
            
                _Set the z-order index for this artwork_
    
    
    - **Video**

        - pos/size/rotate
       
            _By selecting this item you can move/zoom/rotate the selected artwork. (see key Binding)_
            
        - Keep Aspect
    
            _Keep artwork aspect ratio yes/no_
        
        - Animation
        
            _Select an animation you want or none_
        
        - Rest
                 
            _Select a resting animation or none_
            
            _Resting animation start after the main animation finish_ 
        
        - Borders
            You can draw 3 colored border frame around the video with this menu.
            
            - Shape
            
                Set border to rounded or square
            
            - Border1,2,3 Size
            
                Choose the size you want for the borders
                
            - Border1,2,3 Color
            
                Set the color you want for the border (in html color code without tjhe # ex: FFFFFF)
        - Start
        
            _Choose the position you want the video start his animation._
        
        - Time
            
            _Set the time the animation takes to run (in seconde)._
            
        - Delay
            
            _Set the delay before the animation start (in seconde)._
        
        - Crt Scanline
            
            _Add a scanline effect to the video snap_
        
    - **Video Overlay**
    
        _If you dont want to use the border function , you can add a video.png image in the theme folder_
        
        - pos/size/rotate
       
            _By selecting this item you can move/zoom the frame overlay. (see key Binding)_

        - Overlay Below
        
            _Put the overlay below the video snap yes/no_
    
    - **Background**
        - Animation
            
            _For the panning animation, if your background is less than 1.5X your resolution width or height, the background will be stretched_
        
        - Speed
            
            _Animation speed (from 0.1 to 5.0)_ 
 
        - Delay
           
           _Set the delay before the animation start (in seconde)._

* ### Theme Settings

    All options set under this section are related to the system we are on
    - **Globals Settings**

        - Overrides Transitions

            _Enable or disable the Video Transitions_
            
        - Background Stretch
        
            _when using Real Hyperspin theme , stretch only the background to your screen resolution._
            
        - Bezel
        
            _Use bezel on Hyperspin theme (only if background is not set to stretch)_        
        
        - Bezel on top
        
            _Put bezel on top of the artworks or below_
        
        - Background Transitions
        
            _Use background transitions_
            
        - Reload Backgrounds
        
            _Reload transitions when navigating on default theme_
        
        - Aspect
        
            _Theme aspect (Stretch or Center real Hyperspin theme)_

        - Scrolling Text
        
            - Active
            
                _Show/Hide the scrolling text_
                
            - Main Menu Stats
                
                _Show/Hide scrolling stats on main menu_
                
            - Scrolling Text Position
                
                _Align the position of the scrolling text_
                
            - Scrolling Speed 
            
                _Specifies the scrolling text speed_
    
    - **Wheel**
        - Wheel Type
        
            _Choose between wheel position : left, right, top, bottom_        
        
        - Rounded
        
            _Choose between a flat or curved wheel_
     
        - Spin start
        
            _The wheel start spinning when you enter a system _        
            
        - Animations
        
            _Choose the animation you want for the wheel_
        
        - Wheel Transition time
        
            _Time in milliseconds for wheel spin_
        
        - Wheel fade time
        
            _Time in seconds for wheel fade out (negative value disable fading)_
        
        - Wheel fade alpha
        
            _Alpha value of the faded wheel (0.0 - 1.0)_
            
        - Number of wheel
        
            _Number of wheel slot to display_        
            
        - Curve
        
            _Set the curvature of thge wheel (1.0 - 5.0)_        
        
        - Elements Size
        
            _Set the size (scale) of the wheel elements (0.5 - 5.0)_       

        - Center Zoom
        
            _Set the size (scale) of the center wheel elements for a zoom effect when you navigate (0.5 - 5.0)_        
            
        - Medias
        
            _Choose the media used on the wheel (Wheel, Artwork5 (cover), Artwork6 (support) )_        
            
        - Frame
        
            _Set a frame for the wheel elements_

        - Main stats
        
            _Show/Hide scrolling stats on main menu_
        
        - Position
        
            _Align the position/size of the wheel_

    - **Sounds**
        - Game Sound
            
            _Use ambiant games sound_
        
        - Wheel Click
            
            _Use wheel click sound_
    
    - **Pointer**
        - Position
        
            _Set the pointer position/size_
        
        - Animated Pointer
            
            _Use pointer animation_
        
    - **Special Artworks**
        - Special A,B,C
            -  pos/size/rotate
  
                _By selecting this item you can move/zoom/rotate the special_
            
            - Active
                
                _enable or disable this special_
                
            - Start
                
                _Choose the position you want the special start his animation._
                
            - Animations
            
                _Choose the animation you want for the wheel_
            
            - Time In
            
                _Set the time the animation take to come (in seconds)_
            
            - Time Out
            
                _Set the time the animation take to go out (in seconds)_
           
           - Time Length
            
                _Set the time the animation stay at final position (in seconds)_
           
           - Delay
                
                _Set the delay before the animation start (in seconds)_

* ### Refresh stats 
    _**Available only on main menu**_

    Manually refresh the global stats