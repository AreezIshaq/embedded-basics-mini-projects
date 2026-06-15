//what is to be done (main idea)?Connect 4 LEDs. Glow one LED at a time from left to right. Pattern: LED1 → LED2 → LED3 → LED4 → Repeat
#define LED1 1
#define LED3 21
#define LED2 45
#define LED4 13
void setup() {
 pinMode(LED1, OUTPUT);
  pinMode(LED2, OUTPUT);
  pinMode(LED3, OUTPUT);
  pinMode(LED4, OUTPUT);
}

void loop() {
  digitalWrite(LED1,1);delay(300);
 digitalWrite(LED1,0);digitalWrite(LED1,0);digitalWrite(LED1,0);
delay(1000);
 digitalWrite(LED2,0);
  digitalWrite(LED2,1);delay(300);
   digitalWrite(LED2,0); digitalWrite(LED2,0);
   delay(1000);
    digitalWrite(LED3,0);digitalWrite(LED3,0);
    digitalWrite(LED3,1);delay(300);
    digitalWrite(LED3,0);
    delay(1000);
    digitalWrite(LED4,0);digitalWrite(LED4,0);digitalWrite(LED4,0);
    digitalWrite(LED4,1);delay(300);digitalWrite(LED4,0);delay(1000);  
}# 📄 [Click here to view the full Project Report PDF](./LED%20chaser.pdf)

---
