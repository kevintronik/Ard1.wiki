int timer=1000;
int pin=13;
void setup() {
pinMode(13,OUTPUT);
}

void loop() {
digitalWrite(pin,HIGH);
delay(timer);
digitalWrite(pin,LOW);
delay(timer);

}
