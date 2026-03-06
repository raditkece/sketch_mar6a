// Defining the pins for clarity
const int GREEN_LED = 1;
const int YELLOW_LED = 2;
const int RED_LED = 3;

void setup() {
  // Initialize digital pins as outputs
  pinMode(GREEN_LED, OUTPUT);
  pinMode(YELLOW_LED, OUTPUT);
  pinMode(RED_LED, OUTPUT);
}

void loop() {
  // 1. Green Light - Go (stays on for 5 seconds)
  digitalWrite(GREEN_LED, HIGH);
  digitalWrite(YELLOW_LED, LOW);
  digitalWrite(RED_LED, LOW);
  delay(5000);

  // 2. Yellow Light - Slow Down (stays on for 2 seconds)
  digitalWrite(GREEN_LED, LOW);
  digitalWrite(YELLOW_LED, HIGH);
  digitalWrite(RED_LED, LOW);
  delay(2000);

  // 3. Red Light - Stop (stays on for 5 seconds)
  digitalWrite(GREEN_LED, LOW);
  digitalWrite(YELLOW_LED, LOW);
  digitalWrite(RED_LED, HIGH);
  delay(5000);
}
