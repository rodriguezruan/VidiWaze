#include <WiFi.h>
#include <HTTPClient.h>
#include <LiquidCrystal.h>
#include <vector>
#include "config.h"

#if !defined(CONFIG_IDF_TARGET_ESP32S3)
  #error "Este firmware e para o ESP32-S3. Em Ferramentas > Placa, selecione ESP32S3 Dev Module."
#endif

// ── Pinos do ESP32-S3 ────────────────────────────────────────────────────────
// Evitados: 0, 3, 45, 46 (boot), 19 e 20 (USB nativo), 26 a 37 (flash/PSRAM),
// 43 e 44 (serial). No S3 não existem os GPIO 22 a 25.

// LCD 16x2 em modo paralelo: RS, E, D4, D5, D6, D7
LiquidCrystal lcd(4, 5, 6, 7, 15, 16);

// Botões (INPUT_PULLUP: ligar entre o pino e o GND)
// NEXT: toque curto = próximo ponto | segurar 0,8 s = ponto anterior
// CONFIRM: inicia / pausa a coleta
// PREV (opcional): ponto anterior. Sem botão ligado, o pino fica em nível alto e é ignorado.
const int NEXT_BTN    = 14;
const int CONFIRM_BTN = 13;
const int PREV_BTN    = 12;

// ── Pontos de coleta ─────────────────────────────────────────────────────────
const char* POINTS[] = { "eHealth_p01", "eHealth_p02", "eHealth_p03", "eHealth_p04", "eHealth_p05" };
const int NUM_POINTS = sizeof(POINTS) / sizeof(POINTS[0]);

// ── Tempos ───────────────────────────────────────────────────────────────────
const unsigned long CONNECT_TIMEOUT    = 15000;
const unsigned long RECONNECT_INTERVAL = 5000;
const unsigned long SCAN_INTERVAL      = 2000;   // ms entre scans
const unsigned long DEBOUNCE_MS        = 50;
const unsigned long LONG_PRESS_MS      = 800;

// ── Estado ───────────────────────────────────────────────────────────────────
int    pointIndex   = 0;
bool   collecting   = false;
String sessao       = SESSAO;      // vem do config.h; pode trocar pelo Serial
unsigned long bootId        = 0;   // sorteado a cada boot
unsigned long scanCounter   = 0;   // conta os scans enviados neste boot
unsigned long samplesPoint  = 0;   // amostras do ponto atual
int    lastApsFound = 0;
String lastStatus   = "";

unsigned long lastReconnectAttempt = 0;
unsigned long lastScan = 0;

// sample_id único mesmo se a placa reiniciar: bootId * 100000 + contador
unsigned long currentSampleId() {
  return bootId * 100000UL + scanCounter;
}

// ─────────────────────────────────────────────────────────────────────────────
// LCD
// ─────────────────────────────────────────────────────────────────────────────
void lcdLine(int row, String text) {
  while (text.length() < 16) text += ' ';
  lcd.setCursor(0, row);
  lcd.print(text.substring(0, 16));
}

void showStatus() {
  lcdLine(0, POINTS[pointIndex]);
  if (WiFi.status() != WL_CONNECTED) {
    lcdLine(1, "Sem Wi-Fi...");
  } else if (!collecting) {
    lcdLine(1, "Pausado n=" + String(samplesPoint));
  } else {
    lcdLine(1, "n=" + String(samplesPoint) + " AP=" + String(lastApsFound) + " " + lastStatus);
  }
}

// ─────────────────────────────────────────────────────────────────────────────
// Wi-Fi
// ─────────────────────────────────────────────────────────────────────────────
bool connectWiFi() {
  lcdLine(1, "Conectando...");
  Serial.print("Conectando");
  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);
  unsigned long start = millis();
  while (WiFi.status() != WL_CONNECTED && millis() - start < CONNECT_TIMEOUT) {
    delay(300);
    Serial.print(".");
  }
  bool ok = WiFi.status() == WL_CONNECTED;
  Serial.println(ok ? "\nConectado! IP: " + WiFi.localIP().toString() : "\nFalha ao conectar.");
  showStatus();
  return ok;
}

void maybeReconnect() {
  if (WiFi.status() == WL_CONNECTED) return;
  if (millis() - lastReconnectAttempt < RECONNECT_INTERVAL) return;
  lastReconnectAttempt = millis();
  WiFi.disconnect();
  connectWiFi();
}

// ─────────────────────────────────────────────────────────────────────────────
// Controle de ponto e coleta
// ─────────────────────────────────────────────────────────────────────────────
void selectPoint(int newIndex) {
  collecting   = false;            // trocar de ponto sempre pausa
  pointIndex   = newIndex;
  samplesPoint = 0;
  Serial.println("[PONTO] " + String(POINTS[pointIndex]) + " (pausado)");
  showStatus();
}

void nextPoint() { selectPoint((pointIndex + 1) % NUM_POINTS); }
void prevPoint() { selectPoint((pointIndex - 1 + NUM_POINTS) % NUM_POINTS); }

void toggleCollecting() {
  collecting = !collecting;
  lastStatus = "";
  Serial.println(collecting ? "[COLETANDO] " + String(POINTS[pointIndex]) : "[PAUSADO]");
  showStatus();
}

// Detecta só o aperto (borda de descida), sem repetir enquanto o botão está pressionado
bool pressed(int pin, int &lastState, unsigned long &lastChange) {
  int s = digitalRead(pin);
  if (s != lastState && millis() - lastChange > DEBOUNCE_MS) {
    lastChange = millis();
    lastState  = s;
    return s == LOW;
  }
  return false;
}

int nextState = HIGH, confirmState = HIGH, prevState = HIGH;
unsigned long nextChange = 0, confirmChange = 0, prevChange = 0, nextPressStart = 0;

void handleButtons() {
  // NEXT decide ao soltar: toque curto avança, segurar volta
  int s = digitalRead(NEXT_BTN);
  if (s != nextState && millis() - nextChange > DEBOUNCE_MS) {
    nextChange = millis();
    nextState  = s;
    if (s == LOW) {
      nextPressStart = millis();
    } else if (millis() - nextPressStart >= LONG_PRESS_MS) {
      prevPoint();
    } else {
      nextPoint();
    }
  }

  if (pressed(CONFIRM_BTN, confirmState, confirmChange)) toggleCollecting();
  if (pressed(PREV_BTN, prevState, prevChange))          prevPoint();
}

// Comandos pelo Serial (opcionais): NEXT | PREV | OK | SESSAO <nome> | STATUS
void handleSerial() {
  if (!Serial.available()) return;
  String cmd = Serial.readStringUntil('\n');
  cmd.trim();
  if (cmd == "NEXT") nextPoint();
  else if (cmd == "PREV") prevPoint();
  else if (cmd == "OK") toggleCollecting();
  else if (cmd.startsWith("SESSAO ")) {
    sessao = cmd.substring(7);
    sessao.trim();
    Serial.println("[SESSAO] " + sessao);
  } else if (cmd == "STATUS") {
    Serial.println("[STATUS] ponto=" + String(POINTS[pointIndex]) + " sessao=" + sessao +
                   " coletando=" + String(collecting ? "SIM" : "NAO") +
                   " n=" + String(samplesPoint) + " boot=" + String(bootId) +
                   " sample_id=" + String(currentSampleId()));
  } else if (cmd.length() > 0) {
    Serial.println("Comandos: NEXT | PREV | OK | SESSAO <nome> | STATUS");
  }
}

// ─────────────────────────────────────────────────────────────────────────────
// Google Sheets
// ─────────────────────────────────────────────────────────────────────────────
bool sendToSheets(const std::vector<String>& rows) {
  if (rows.empty() || WiFi.status() != WL_CONNECTED) return false;

  String json = "{\"data\":[";
  for (size_t i = 0; i < rows.size(); i++) {
    if (i > 0) json += ",";
    json += rows[i];
  }
  json += "]}";

  HTTPClient http;
  // O Apps Script grava os dados ANTES de responder com 302; não seguimos o redirect.
  http.setFollowRedirects(HTTPC_DISABLE_FOLLOW_REDIRECTS);
  http.begin(SHEETS_URL);
  http.addHeader("Content-Type", "application/json");
  int code = http.POST(json);
  http.end();

  Serial.println("[SHEETS] HTTP " + String(code));
  return code == 200 || code == 302;
}

// ─────────────────────────────────────────────────────────────────────────────
// Scan
// ─────────────────────────────────────────────────────────────────────────────
void scanAndSend() {
  int n = WiFi.scanNetworks(false, true);
  unsigned long sid = currentSampleId();
  std::vector<String> rows;

  for (int i = 0; i < n; i++) {
    if (WiFi.SSID(i) != SCAN_SSID) continue;
    // colunas: label, ssid, bssid, rssi_dbm, sample_id, sessao
    String row = "[\"" + String(POINTS[pointIndex]) + "\",\"" + String(SCAN_SSID) + "\",\"" +
                 WiFi.BSSIDstr(i) + "\",\"" + String(WiFi.RSSI(i)) + "\",\"" +
                 String(sid) + "\",\"" + sessao + "\"]";
    rows.push_back(row);
  }
  WiFi.scanDelete();

  lastApsFound = rows.size();
  bool ok = sendToSheets(rows);
  lastStatus = ok ? "OK" : "ERRO";
  if (ok) {
    scanCounter++;
    samplesPoint++;
  }
  Serial.println("[SCAN] " + String(POINTS[pointIndex]) + " APs=" + String(lastApsFound) +
                 " n=" + String(samplesPoint) + " sample_id=" + String(sid) + " " + lastStatus);
  showStatus();
}

// ─────────────────────────────────────────────────────────────────────────────
void setup() {
  Serial.begin(115200);
  delay(500);

  pinMode(NEXT_BTN, INPUT_PULLUP);
  pinMode(CONFIRM_BTN, INPUT_PULLUP);
  pinMode(PREV_BTN, INPUT_PULLUP);

  lcd.begin(16, 2);
  lcdLine(0, "VidiWaze coleta");
  lcdLine(1, "Sessao: " + sessao);
  delay(1500);

  WiFi.mode(WIFI_STA);
  WiFi.setSleep(false);
  bootId = (esp_random() % 19999UL) + 1;   // 1 a 19999 (o rádio ligado melhora o sorteio)
  Serial.println("[BOOT] sessao=" + sessao + " boot=" + String(bootId));

  connectWiFi();
  Serial.println("Botoes: NEXT (14, segurar = voltar) / CONFIRM (13) / PREV (12, opcional)");
  Serial.println("Serial: NEXT | PREV | OK | SESSAO <nome> | STATUS");
}

void loop() {
  handleButtons();
  handleSerial();
  maybeReconnect();

  if (collecting && WiFi.status() == WL_CONNECTED && millis() - lastScan >= SCAN_INTERVAL) {
    lastScan = millis();
    scanAndSend();
  }
}
