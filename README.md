# Naan-Mudhalvan-
The Buzzer Project using Arduino is a simple alarm system that produces sound alerts when certain conditions are met. A buzzer is connected to the Arduino board, which controls it through digital signals. When the Arduino sends a HIGH signal, the buzzer turns ON and produces sound; when a LOW signal is given, the buzzer turns OFF.  
int buzzer = 8;  
int button = 7;  

void setup() {
  pinMode(buzzer, OUTPUT);
  pinMode(button, INPUT);
}

void loop() {
  if (digitalRead(button) == HIGH) {
    digitalWrite(buzzer, HIGH); // buzzer ON
  } else {
    digitalWrite(buzzer, LOW);  // buzzer OFF
  }
}
