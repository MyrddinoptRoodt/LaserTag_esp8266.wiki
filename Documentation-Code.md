# wiki **LaserTag_esp8266**
This wiki contains a brief overview of the code.
## The code
#### **Before the functions some basic stored values and basic configuration are set (from line 1 to 141)**

The code is plit up into a few ‘main’ functions

<br/></br>

### **The first part contains the ‘pre setup functions’: before the void-setup(144-315)**
<p></p>

#### **Firstly: ‘void setup_wifi’ (144-167)**

This function tries to connect the esp to a wifi connection.
<p></p>

#### **There is also an ‘callback’ function, this function listens on to mqtt communication (170-257).**
This is important for proper functionning with an mqtt server: it listens to receive a configuration message



#### **The combination of the functions msOverlay, and the drawFramex functions are in charge to display information on the screen (260-315).**



</br></br>


### **The setup function (319-365)**
Here the pre-setupfunctions are called and configured, other features (such as the pins) are also configured and started. 


</br></br>


### **The post-setup function**


#### **The first of the post-setup functions is the reconnect function (369-396)**
This function tries to reconnect when the connection to the mqtt server is lost.


#### **The function void buzzerfun (399-414)**
This part plays a beeb when for example when shot.


#### **The changeteams function (417-481)**
This function makes it possible to change the teams by overiding a few settings. This is only used in a legacy mode.


#### **The prepare_shot function (484-541)**
This function shoots a binary string to the enemy.

#### **The get_damage function (545-612)**
This function has manages the receiving of the damage with data it receives from the ‘decodeData’ function.


#### **The decodeData function (617-713)**
This function decodes incomming shots into binary strings and decides if shots are valid or not, this function pipes data trough to the get_damage function


#### **The changeGuns function (717-851)**
This function manages the changing of guntype (this only works in “legacy” modes: not connected to an mqtt server) and everything that comes with it.


</br></br>


### **The “main function” (void loop)(855-1052)**
this function more or less is the interactive layer, this function updates settings, values,... and calls the post setup functions when nessecary. This is the layer where the game is run.
