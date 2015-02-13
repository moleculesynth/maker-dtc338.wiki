This project began while discussing with Justin Williams that it is possible to make the Processing ([Processing.org](http://www.processing.org)) and Arduino programs "talk" with one another. With this in mind I began by following the tutorial found on [Spark Fun](https://learn.sparkfun.com/tutorials/connecting-arduino-to-processing). With this code the mouse or mouse pad serves as the switch by changing values on the serial port when clicked. I made a few tweaks in processing by printing out my own custom canvas on the screen. Once I had one led working I thought it would be fun to make two leds swap on/off at different serial values. I successfully made two leds alternate turning on and off, see the video here: [Youtube](https://www.youtube.com/watch?v=i-92X6yAabw). 

By using these two programs together, one could easily make an interactive art exhibit. One might make a game that has leds to serve as cues (green, yellow, red) or play sounds through the arduino. From this process I have learned how to make two programs communicate and change on/off values.

## Arduino to Processing

`char val; // Data received from the serial port`
`int ledPin = 13; // Set the pin to digital I/O 13`
`int ledPin2 = 12; // Set the pin to digital I/O 12`
`boolean ledLow = LOW; //to toggle our LED`
`boolean ledHigh = HIGH;`


`void setup() `
`{`
  `pinMode(ledPin, OUTPUT); // Set pin as OUTPUT`
  `pinMode(ledPin2, OUTPUT); // Set pin as OUTPUT`
  `//initialize serial communications at a 9600 baud rate`
  `Serial.begin(9600);`
  `establishContact();  // send a byte to establish contact until receiver responds `
`}`



`void loop()`
`{`
  `if (Serial.available() > 0) { // If data is available to read,`
    `val = Serial.read(); // read it and store it in val`

    `if(val == '1') //if we get a 1`
    `{`
       `ledLow = !ledLow; //flip the ledState`
       `digitalWrite(ledPin, ledLow); `
       
       `ledHigh = !ledHigh; //flip the ledState`
       `digitalWrite(ledPin2, ledHigh);`
    `}`
    `delay(100);`
    
  `} `
    `else {`
    `Serial.println("What's up DTC338?"); //send back a message`
    `delay(50);`
    `}`
`}`


`void establishContact() {`
  `while (Serial.available() <= 0) {`
  `Serial.println("Contact Established");   // send a capital a message`
  `delay(300);`
  `}`
`}`

## Processing to Arduino

`import processing.serial.*; //import the Serial library`
 
`Serial myPort;  //the Serial port object`
`String val;`
`int bg; // int to hold color of background in RGB`
`PImage img; // declare variable "a" of type PImage`
`// since we're doing serial handshaking, `
`// we need to check if we've heard from the microcontroller`
`boolean firstContact = false;`

`void setup() {`
  `size(650, 650); //make our canvas 650 x 650 pixels big`
  `bg = color(91, 186, 158); // value of background color in RGB`
 
  `img = loadImage("AM.png"); // load image (placed in directory of your project)`

  `//  initialize your serial port and set the baud rate to 9600`
  `myPort = new Serial(this, Serial.list()[5], 9600); `
  `// In Arduino click Tools > Serial Port and this is the number according `
  `// to how far down your usb port is on the list, in my case it was the 5th`
  `myPort.bufferUntil('\n'); `
`}`

`void draw() {`
  `background(bg); // Set backgruoud color to value stored in bg`
  `image(img, 0, 0); // Displays the image at its actual size at point (0,0)`
`}`

`void serialEvent( Serial myPort) {`
`//put the incoming data into a String - `
`//the '\n' is our end delimiter indicating the end of a complete packet`
`val = myPort.readStringUntil('\n');`
`//make sure our data isn't empty before continuing`
`if (val != null) {`
  `//trim whitespace and formatting characters (like carriage return)`
  `val = trim(val);`
  `println(val);`

  `//look for our 'A' string to start the handshake`
  `//if it's there, clear the buffer, and send a request for data`
  `if (firstContact == false) {`
    `if (val.equals("Contact Established")) {`
      `myPort.clear();`
      `firstContact = true;`
      `myPort.write("Contact Established");`
      `println("contact");`
    `}`
  `}`
  `else { //if we've already established contact, keep getting and parsing data`
    `println(val);`

    `if (mousePressed == true) `
    `{                           //if we clicked in the window`
      `myPort.write('1');        //send a 1`
      `println("Mouse Clicked");`
    `}`

    `// when you've parsed the data you have, ask for more:`
    `myPort.write("A");`
    `}`
  `}`
`}`

