# 🎶 Dancing Lights using Arduino

This project creates a **dancing light effect** using multiple LEDs that turn ON and OFF in sequence, giving the appearance of lights moving or dancing.

## 🔧 Components Used
- Arduino Uno  
- 6 LEDs (you can use more or fewer)  
- 220Ω resistors  
- Jumper wires  
- Breadboard  

## ⚙️ Working Principle
The LEDs are connected to different Arduino pins.  
By turning them ON and OFF in a timed pattern, it creates the illusion of **moving or dancing lights**.  
This concept is often used in **decoration, music sync lights, and signal displays**.

## 🧠 Learning Outcome
- Controlling multiple GPIO pins  
- Timing and sequencing using `delay()`  
- Creating visual patterns with LEDs  


https://github.com/user-attachments/assets/39a83c66-9183-4e87-9658-052056cdc83f


## 📁 Code

### 🔹 `dancing_lights.ino`
```cpp
int leds[] = {2, 3, 4, 5, 6, 7};
int numLeds = 6;

void setup() {
  for (int i = 0; i < numLeds; i++) {
    pinMode(leds[i], OUTPUT);
  }
}

void loop() {
  // Move lights forward
  for (int i = 0; i < numLeds; i++) {
    digitalWrite(leds[i], HIGH);
    delay(200);
    digitalWrite(leds[i], LOW);
  }

  // Move lights backward
  for (int i = numLeds - 1; i >= 0; i--) {
    digitalWrite(leds[i], HIGH);
    delay(200);
    digitalWrite(leds[i], LOW);
  }
}
