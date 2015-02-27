// Adapted from the Sweep and Button example code
// Adaption by Michael Meissner, arduino@the-meissners.org

#include <Servo.h> 

// Servo's black wire is connected to ground, red wire to 5 volts
// and white wire to button 9

Servo shutter;                                  // servo to fire shutter release
const int pin_shutter	= 9;		// pin servo is on
const int pos_reset		= 0;		// position to fire
const int pos_fire		= 90;	// position to fire

// Push button has ground connected to 10k resistor, and then button 12 and 5 volts
const int pin_button		= 12;	// pin button is on
int state;						// current button state

// Standard on-board led
const int pin_led		= 13;	// pin LED is on

void setup()
{ 
  // set up the button
  pinMode (pin_button, INPUT);
  state = digitalRead (pin_button);

  // set up the LED, turning it off initially
  pinMode (pin_led, OUTPUT);
  digitalWrite (pin_led, LOW);

  // set up the servo, resetting it to the initial position
  shutter.attach (pin_shutter);
  shutter.write (pos_reset);
} 


void loop() 
{
  int new_state = digitalRead (pin_button);
  if (new_state != state)
    {
      state = new_state;

      // If the button is HIGH, turn on the LED and set the servo to fire.
      // Otherwise turn off the LED and reset the servo
      digitalWrite (pin_led, state);
      shutter.write ((state == HIGH) ? pos_fire : pos_reset);
    }
} 