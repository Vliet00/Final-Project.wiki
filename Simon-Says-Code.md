//Joshua Lindsay
//Simon Says
//Professor Cortesi
//Due May 8th, 2018


//Puts the button and led pins into an array
int buttons[] = {3, 5, 7, 9}; //Button pin locations
int leds[] = {2, 4, 6, 8};  // LED pin locations

int sequence[100]; //Sets the maximum number of integers in the sequence to 100 

int largestIndex = 0;

int buttonPin = 2;

const int START = 0; //Before user starts the game
const int PLAY = 1;  //While the game is going on
const int GAMEOVER = 2; //After the user loses the game

int gameState;

long time = 0;
long 2time = 0;

//Setup
void setup() { 

  for(int pin=0; pin<4; pin++)
  {
    pinMode(leds[pin], OUTPUT);
  }
  
  for(int pin=0; pin<4; pin++)
  {
    pinMode(buttons[pin], INPUT);
  }
  
  Serial.begin(10000);

  gameState = START; // Start of game
  randomSeed(analogRead(40)); //Random number generator
  
}

//Loop

void loop() {
  
  if(gameState == START)
  {
    waitToStart();
  }
  else if(gameState == PLAY)
  {
    Serial.println("Start"); 
    showSequence(); //Shows pattern
    readSequence(); //Reads pattern
  }
  else if(gameState == GAMEOVER)
  {
    Serial.println("Gameover");
    blinkAll(5); //Blinks lights when player loses
    gameState = START; //Waits for new game to start
  }
  
}

void showSequence()
{

  //blinkRed(2);
  
  sequence[largestIndex] = random(0,4); 
  Serial.println(sequence[largestIndex]); 
  largestIndex++;
  
  for(int index=0; index<largestIndex; index++)
  {
     delay(500);
     digitalWrite(leds[sequence[index]], HIGH);
     delay(1000);
     digitalWrite(leds[sequence[index]], LOW);
  }
  //blinkGreen(2);
  
}

void readSequence()
{
  
  //blinkYellow(2);
  int positionPressed;
  boolean madeMistake = false;
  

  
  for(int index=0; index<largestIndex & madeMistake == false; index++)
  { 
    Serial.println(sequence[index]);
    
    positionPressed = waitForButton(9000); // 0, 1, 2, or 3 
    Serial.println(positionPressed); 
    if(positionPressed == -1 | positionPressed != sequence[index])
    {
        madeMistake = true; // Exit the loop.
    gameState = GAMEOVER;
    }
  }
  //blinkBlue(2);
}



// Returns the position of Button pressed (0, 1, 2, or 3) or -1 if no button is pressed in the time period.
int waitForButton(int delay)
{
  int buttonPressed = -1;
  int input;
  boolean buttonBackUp = false;
  
  time = millis();     // The number of milliseconds  
  
  while (time - 2time < delay & buttonBackUp == false)
  {
    //See if button is pushed
    for(int pin = 0; pin < 4 & buttonBackUp == false; pin++)
    {
      if(digitalRead(buttons[pin]) == HIGH)
      {
        buttonPressed = pin;
        
        // Show the LED pushed.
        digitalWrite(leds[pin], HIGH);
              
        while (time - 2time < delay & buttonBackUp == false)
        {
          input = digitalRead(buttons[pin]);
          if(input == LOW)
          {
            buttonBackUp = true;
          }
          time = millis();
        }
        
        // Turn the LED pushed off.
        digitalWrite(leds[pin], LOW);
        
        if(time - 2time > delay) //Seeing if the player took too long
        {
          buttonPressed = -1; //User loses the game
        }
      }
    }

    time = millis();
  }
  
  return buttonPressed; //Returns which buttons the player pushes
}

void waitToStart()
{
  int buttonPressed = -1;
  allOff();
  
  for(int pin = 0; pin < 4; pin++)
  {
    if(buttonPressed == -1)
    {
      digitalWrite(leds[pin], HIGH);
      buttonPressed = waitForButton(800);
      digitalWrite(leds[pin], LOW);
    }
  }
  
  if(buttonPressed != -1) //If a button is pushed
  {
    delay(10000); //Allows player 10 seconds to push the button before losing
    largestIndex = 0; // Restart
    gameState = PLAY; 
  }
}

void allOff() // Turn all LEDs off.
{
  for(int pin = 0; pin < 4; pin++)
  {
    digitalWrite(leds[pin], LOW);
  }
}

void allOn()  // Turns all the LEDs on.
{
  for(int pin = 0; pin < 4; pin++)
  {
    digitalWrite(leds[pin], HIGH);
  }
}

boolean readAnyButton(int delay) //Starts the game when a player hits any button
{
  boolean buttonDown = false;
  
  time = millis();     // The number of milliseconds
  2time = time; 
  
  while (time - 2time < delay & buttonDown == false)
  {
    for(int pin = 0; pin < 4; pin++) //Record button pushed
    {
      if(digitalRead(buttons[pin]) == HIGH)
      {
        buttonDown = true;
      }
    }

    time = millis();
  }
  
  return buttonDown; //Returns button pushed
}

void flashAll(int times) //Flashes all lights to start game/ or when losing or winning
{
  for(int count = 0; count < times; count++)
  {
    allOn();
    delay(300); //Delays between flashes
    allOff();
    delay(300);
  } 
}

void flashRed(int times) //Red led flashing
{
  for(int count = 0; count < times; count++)
  {
    digitalWrite(leds[0], HIGH);
    delay(300);                //Delays
    digitalWrite(leds[0], LOW); 
    delay(300);
  } 
}

void flashGreen(int times) //Green led flashing
{
  for(int count = 0; count < times; count++)
  {
    digitalWrite(leds[1], HIGH);
    delay(300);               /Delays
    digitalWrite(leds[1], LOW);
    delay(300);
  } 
}

void flashYellow(int times) //Yellow led flashing
{
  for(int count = 0; count < times; count++)
  {
    digitalWrite(leds[2], HIGH);
    delay(300);                //Delays
    digitalWrite(leds[2], LOW);
    delay(300);
  } 
}

void flashBlue(int times) //Blue led flashing
{
  for(int count = 0; count < times; count++)
  {
    digitalWrite(leds[3], HIGH);
    delay(300);                 /Delays
    digitalWrite(leds[3], LOW);
    delay(300);
  } 
}
