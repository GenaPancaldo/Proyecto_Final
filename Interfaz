import processing.serial.*;

Serial puerto;


ArrayList<String> consolaSerie = new ArrayList<String>();
int maxLineasConsola = 4; 

String textoEntrada = "";
boolean escribiendoEnConsola = true;

ArrayList<String> panelDerecho = new ArrayList<String>();
String tituloPanelDerecho = "Historico";

int totalPermitidos = 0;
int totalDenegados = 0;
boolean modoGrafico = false;

float btnX = 40;
float btnW = 360;
float btnH = 100;
float[] btnY = {40, 165, 290, 415};
String[] btnTextos = {
  "Abrir/Cerrar\nmanualmente",
  "Registrar tarjeta",
  "Lista de tarjetas\nregistradas",
  "Mostrar grafico de\nentrada salida"
};

float infX = 15;
float infY = 530;
float infW = 820;
float infH = 135;

void setup() {
  size(850, 680);
  textFont(createFont("Arial", 16));
  
  printArray(Serial.list());
  
  if (Serial.list().length > 0) {
    String nombrePuerto = Serial.list()[1];
    puerto = new Serial(this, nombrePuerto, 9600);
    puerto.bufferUntil('\n');
    agregarConsola("Conectado a " + nombrePuerto);
  } else {
    agregarConsola("ERROR: No se detecto ningun Arduino conectado.");
  }
  
  panelDerecho.add("Esperando eventos o consulta...");
}

void draw() {
  background(255);
  
  stroke(0);
  strokeWeight(3);
  noFill();
  rect(15, 15, width - 30, height - 30);
  
  // 1. Dibujar los 4 botones de la izquierda
  for (int i = 0; i < 4; i++) {
    boolean sobreBoton = mouseX > btnX && mouseX < btnX + btnW &&
                         mouseY > btnY[i] && mouseY < btnY[i] + btnH;
    
    stroke(0);
    strokeWeight(3);
    fill(sobreBoton ? color(230, 240, 255) : color(255));
    rect(btnX, btnY[i], btnW, btnH);
    
    fill(0);
    textAlign(LEFT, CENTER);
    textSize(17);
    text(btnTextos[i], btnX + 25, btnY[i] + btnH / 2);
  }
  
  float derX = 440;
  float derY = 40;
  float derW = 370;
  float derH = 475;
  
  stroke(0);
  strokeWeight(3);
  fill(255);
  rect(derX, derY, derW, derH);
  
  fill(0);
  textAlign(LEFT, TOP);
  textSize(18);
  text(tituloPanelDerecho, derX + 20, derY + 15);
  line(derX, derY + 45, derX + derW, derY + 45);
  
  if (modoGrafico) {
    dibujarGraficoBarras(derX, derY + 55, derW, derH - 65);
  } else {
    textSize(13);
    float yTexto = derY + 58;
    for (String linea : panelDerecho) {
      if (yTexto < derY + derH - 20) {
        text(linea, derX + 15, yTexto, derW - 30, 35);
        yTexto += 24;
      }
    }
  }
  
  stroke(0);
  strokeWeight(3);
  fill(248);
  rect(infX, infY, infW, infH);
  
  fill(0);
  textAlign(LEFT, TOP);
  textSize(14);
  text("Mensajes del monitor serie (>> Salida PC | << Entrada Arduino):", infX + 15, infY + 8);
  
  textSize(13);
  float yConsola = infY + 30;
  for (String msg : consolaSerie) {
    text(msg, infX + 15, yConsola);
    yConsola += 16;
  }
  
  float inputX = infX + 15;
  float inputY = infY + infH - 34;
  float inputW = infW - 30;
  float inputH = 26;
  
  stroke(escribiendoEnConsola ? color(0, 120, 215) : color(150));
  strokeWeight(2);
  fill(255);
  rect(inputX, inputY, inputW, inputH, 4);
  
  String cursor = (escribiendoEnConsola && (frameCount / 30) % 2 == 0) ? "|" : "";
  
  textAlign(LEFT, CENTER);
  textSize(13);
  if (textoEntrada.length() == 0 && !escribiendoEnConsola) {
    fill(140);
    text("Haz clic aqui para escribir y presiona ENTER para enviar...", inputX + 10, inputY + inputH / 2);
  } else {
    fill(0);
    text("> " + textoEntrada + cursor, inputX + 10, inputY + inputH / 2);
  }
}

void mousePressed() {
  if (mouseX > infX && mouseX < infX + infW &&
      mouseY > infY && mouseY < infY + infH) {
    escribiendoEnConsola = true;
  } else {
    escribiendoEnConsola = false;
  }

  if (puerto == null) return;
  
  for (int i = 0; i < 4; i++) {
    if (mouseX > btnX && mouseX < btnX + btnW &&
        mouseY > btnY[i] && mouseY < btnY[i] + btnH) {
      
      if (i == 0) {
        enviarComando("A");
      } 
      else if (i == 1) {
        enviarComando("S");
      } 
      else if (i == 2) {
        modoGrafico = false;
        tituloPanelDerecho = "Lista de tarjetas registradas";
        panelDerecho.clear();
        enviarComando("L");
      } 
      else if (i == 3) {
        modoGrafico = !modoGrafico;
        if (modoGrafico) {
          tituloPanelDerecho = "Grafico Entrada / Salida";
        } else {
          tituloPanelDerecho = "Historico";
          panelDerecho.clear();
          enviarComando("H");
        }
      }
    }
  }
}

void keyPressed() {
  if (!escribiendoEnConsola) return;
  
  if (key == ENTER || key == RETURN) {
    if (textoEntrada.length() > 0) {
      if (puerto != null) {
        enviarComando(textoEntrada);
      } else {
        agregarConsola("ERROR: Puerto serie no disponible (" + textoEntrada + ")");
      }
      textoEntrada = ""; 
    }
  } else if (key == BACKSPACE) {
    if (textoEntrada.length() > 0) {
      textoEntrada = textoEntrada.substring(0, textoEntrada.length() - 1);
    }
  } else if (key != CODED && key >= 32 && key <= 126) {
    textoEntrada += key;
  }
}

void enviarComando(String cmd) {
  puerto.write(cmd + "\n");
  agregarConsola(">> ENVIADO: " + cmd);
}

void serialEvent(Serial p) {
  String dato = p.readStringUntil('\n');
  if (dato != null) {
    dato = trim(dato);
    if (dato.length() == 0) return;
    
    agregarConsola("<< ARDUINO: " + dato);
    
    if (dato.contains("PERMITIDO")) {
      totalPermitidos++;
    } else if (dato.contains("DENEGADO")) {
      totalDenegados++;
    }
    
    if (dato.startsWith("USR:")) {
      agregarPanelDerecho(dato.substring(4));
    } else if (dato.startsWith("LOG:") || dato.contains("UID:")) {
      String limpio = dato.startsWith("LOG:") ? dato.substring(4) : dato;
      if (!modoGrafico && tituloPanelDerecho.equals("Historico")) {
        agregarPanelDerecho(limpio);
      }
    }
  }
}

void agregarConsola(String texto) {
  consolaSerie.add(texto);
  if (consolaSerie.size() > maxLineasConsola) {
    consolaSerie.remove(0);
  }
}

void agregarPanelDerecho(String texto) {
  panelDerecho.add(texto);
  if (panelDerecho.size() > 16) {
    panelDerecho.remove(0);
  }
}

void dibujarGraficoBarras(float x, float y, float w, float h) {
  int maximo = max(1, max(totalPermitidos, totalDenegados));
  float maxAlturaBarra = h - 90;
  
  float hPerm = map(totalPermitidos, 0, maximo, 0, maxAlturaBarra);
  float hDen = map(totalDenegados, 0, maximo, 0, maxAlturaBarra);
  
  float baseY = y + h - 40;

  stroke(0);
  strokeWeight(2);
  line(x + 30, baseY, x + w - 30, baseY);

  fill(60, 180, 90);
  rect(x + 65, baseY - hPerm, 80, hPerm);
  fill(0);
  textAlign(CENTER, BOTTOM);
  text(totalPermitidos, x + 105, baseY - hPerm - 5);
  textAlign(CENTER, TOP);
  text("Permitidos", x + 105, baseY + 8);

  fill(220, 70, 70);
  rect(x + 215, baseY - hDen, 80, hDen);
  fill(0);
  textAlign(CENTER, BOTTOM);
  text(totalDenegados, x + 255, baseY - hDen - 5);
  textAlign(CENTER, TOP);
  text("Denegados", x + 255, baseY + 8);
}
