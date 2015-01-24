I didn't get this done in class but after class. Here is SOS using the Blink program. I hope I am posting this to the correct place. Any suggestions on how to shorten the code is welcome.  RN

/*
  Blink
  Turns on an LED on for one second, then off for one second, repeatedly.
  This example code is in the public domain.

  modified 8 May 2014
  by Scott Fitzgerald

  Morse Code for SOS is 3 dots then 3 dashes then 3 dots. A dash is three times longer than a dot, a space between letters is the same length as a dash and the space between words is 7 times longer than a dot.

modified 23 January 2015
by Rosemary Nielson
 */


// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin 13 as an output.
  pinMode(13, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(13, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(500);              // wait for a half second
  digitalWrite(13, LOW);    // turn the LED off by making the voltage LOW
  delay(500);              // wait for a half second
  digitalWrite(13, HIGH);  //second dot of the S
  delay(500);
  digitalWrite(13, LOW);
  delay(500);
  digitalWrite(13, HIGH);  //third dot of the S
  delay(500);
  digitalWrite(13, LOW);    //pause between letters
  delay(1500);
  digitalWrite(13, HIGH);    //first dash of the O
  delay(1500);
  digitalWrite(13, LOW);
  delay(500);
  digitalWrite(13, HIGH);    //Second dash of the O
  delay(1500);
  digitalWrite(13, LOW);
  delay(500);
  digitalWrite(13, HIGH);    //Third dash of the O
  delay(1500);
  digitalWrite(13, LOW);      //pause between letters
  delay(1500); 
  digitalWrite(13, HIGH);    //first dat of second S or copy and paste the first S
  delay(500);                // wait for a half second
  digitalWrite(13, LOW);    // turn the LED off by making the voltage LOW
  delay(500);                  // wait for a half second
  digitalWrite(13, HIGH);
  delay(500);
  digitalWrite(13, LOW);
  delay(500);
  digitalWrite(13, HIGH);
  delay(500);
  digitalWrite(13, LOW);     //pause between words
  delay(3500);              //repeat begins
}