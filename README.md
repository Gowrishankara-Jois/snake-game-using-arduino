#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

// ================= OLED =================
#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
#define OLED_RESET -1

Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);

// ================= JOYSTICK =================
#define JOY_X A1
#define JOY_Y A0

// ================= SNAKE =================
#define CELL_SIZE 4
#define MAX_SNAKE 100

int snakeX[MAX_SNAKE];
int snakeY[MAX_SNAKE];

int snakeLength = 5;

// Initial direction → RIGHT
int dirX = 1;
int dirY = 0;

// Food
int foodX;
int foodY;

bool gameOver = false;

// ======================================================
// SPAWN FOOD
// ======================================================
void spawnFood() {

  foodX = random(0, SCREEN_WIDTH / CELL_SIZE) * CELL_SIZE;
  foodY = random(0, SCREEN_HEIGHT / CELL_SIZE) * CELL_SIZE;
}

// ======================================================
// SETUP
// ======================================================
void setup() {

  // OLED Start
  display.begin(SSD1306_SWITCHCAPVCC, 0x3C);

  display.clearDisplay();
  display.display();

  randomSeed(analogRead(A2));

  // Initial Snake Position
  for (int i = 0; i < snakeLength; i++) {

    snakeX[i] = 40 - (i * CELL_SIZE);
    snakeY[i] = 20;
  }

  spawnFood();
}

// ======================================================
// MAIN LOOP
// ======================================================
void loop() {

  if (gameOver) {

    showGameOver();
    return;
  }

  readJoystick();

  moveSnake();

  wrapSnake();

  checkFood();

  checkSelfCollision();

  drawGame();

  delay(120);
}

// ======================================================
// READ JOYSTICK
// ======================================================
void readJoystick() {

  int xValue = analogRead(JOY_X);
  int yValue = analogRead(JOY_Y);

  // UP
  if (yValue < 300) {

    if (dirY != 1) {

      dirX = 0;
      dirY = -1;
    }
  }

  // DOWN
  else if (yValue > 700) {

    if (dirY != -1) {

      dirX = 0;
      dirY = 1;
    }
  }

  // LEFT
  else if (xValue < 300) {

    if (dirX != 1) {

      dirX = -1;
      dirY = 0;
    }
  }

  // RIGHT
  else if (xValue > 700) {

    if (dirX != -1) {

      dirX = 1;
      dirY = 0;
    }
  }
}

// ======================================================
// MOVE SNAKE
// ======================================================
void moveSnake() {

  // Move Body
  for (int i = snakeLength - 1; i > 0; i--) {

    snakeX[i] = snakeX[i - 1];
    snakeY[i] = snakeY[i - 1];
  }

  // Move Head
  snakeX[0] += dirX * CELL_SIZE;
  snakeY[0] += dirY * CELL_SIZE;
}

// ======================================================
// WRAP AROUND
// ======================================================
void wrapSnake() {

  // Left
  if (snakeX[0] < 0) {
    snakeX[0] = SCREEN_WIDTH - CELL_SIZE;
  }

  // Right
  if (snakeX[0] >= SCREEN_WIDTH) {
    snakeX[0] = 0;
  }

  // Top
  if (snakeY[0] < 0) {
    snakeY[0] = SCREEN_HEIGHT - CELL_SIZE;
  }

  // Bottom
  if (snakeY[0] >= SCREEN_HEIGHT) {
    snakeY[0] = 0;
  }
}

// ======================================================
// FOOD CHECK
// ======================================================
void checkFood() {

  if (snakeX[0] == foodX &&
      snakeY[0] == foodY) {

    if (snakeLength < MAX_SNAKE) {

      snakeLength++;
    }

    spawnFood();
  }
}

// ======================================================
// SELF COLLISION
// ======================================================
void checkSelfCollision() {

  for (int i = 1; i < snakeLength; i++) {

    if (snakeX[0] == snakeX[i] &&
        snakeY[0] == snakeY[i]) {

      gameOver = true;
    }
  }
}

// ======================================================
// DRAW GAME
// ======================================================
void drawGame() {

  display.clearDisplay();

  // Draw Snake
  for (int i = 0; i < snakeLength; i++) {

    display.fillRect(
      snakeX[i],
      snakeY[i],
      CELL_SIZE,
      CELL_SIZE,
      WHITE
    );
  }

  // Draw Food
  display.fillRect(
    foodX,
    foodY,
    CELL_SIZE,
    CELL_SIZE,
    WHITE
  );

  // Score
  display.setTextSize(1);
  display.setTextColor(WHITE);

  display.setCursor(0, 0);
  display.print("Score:");
  display.print(snakeLength - 5);

  display.display();
}

// ======================================================
// GAME OVER SCREEN
// ======================================================
void showGameOver() {

  display.clearDisplay();

  display.setTextSize(2);
  display.setTextColor(WHITE);

  display.setCursor(10, 20);
  display.print("GAME");

  display.setCursor(10, 42);
  display.print("OVER");

  display.display();
}# snake-game-using-arduino
The basic snake game which follows for food using arduino and oled and controlled the movement of snake by joystick module
