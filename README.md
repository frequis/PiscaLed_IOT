# Pisca Led

## Parte 1

A atividade utilizou os seguintes componentes:
- 1x Led
- 1x Protoboard
- 1x Placa Uno R3 (Arduino)
- 1x Resistor
- 2x Jumper Macho-Macho

Antes de conectar a placa no protoboard com os jumpers, podemos realizar um teste com o mesmo código que será utilizado se for configurada a entrada 13 para fazer a conexão com o circuito. Isso ocorre já que esse o Led dessa placa está ligado o pino 13. Segue a demonstração e código utilizado:

![Arduino em funcionamento](assets/Arduino.gif)


```c++
// código do Pisca Led

void setup() {
  pinMode(13, OUTPUT);
}

void loop() {
  digitalWrite(13, HIGH);
  delay(1000);
  digitalWrite(13, LOW);
  delay(1000);
}
```

## Parte 2

A placa Uno foi conectada ao protoboard através de dois jumpers, um do GND e outro do pino 13. O LED foi conectado com um resistor em série de 220Ω para proteção contra sobrecarga de corrente.

![Led piscando](assets/PiscaLed.gif)

# Indo Além - Led RGB

Materias utilizados:
- 1x Led RGB
- 1x Protoboard
- 1x Placa Uno R3 (Arduino)
- 3x Resistor
- 4x Jumper Macho-Macho

O LED RGB foi conectado ao protoboard com três resistores, um para cada cor (vermelho, verde e azul), limitando a corrente de cada canal. Os terminais correspondentes foram ligados aos pinos digitais do Arduino, enquanto o terminal comum do LED foi conectado ao GND.

```c++
// código para o Led RGB trocar de cor

const byte RED = 9;
const byte GREEN = 10;
const byte BLUE = 11;

void setup() {
  pinMode(RED, OUTPUT);
  pinMode(GREEN, OUTPUT);
  pinMode(BLUE, OUTPUT);
}
void loop() {
  while(true){
    for (int i = 0; i < 255; i += 1){
        analogWrite(GREEN, 0);
        analogWrite(BLUE, 0);
        analogWrite(RED, i);
        delay(1);
    }
    for (int i = 0; i < 255; i += 1){
        analogWrite(RED, 0);
        analogWrite(BLUE, 0);
        analogWrite(GREEN, i);
        delay(1);
    }
    for (int i = 0; i < 255; i += 1){
        analogWrite(GREEN, 0);
        analogWrite(RED, 0);
        analogWrite(BLUE, i);
        delay(1);
    }
  }
}
```

Este código Arduino controla o Led RGB usando três pinos PWM (9, 10 e 11) para criar um efeito de transição entre cores. Através de três loops sequenciais, cada um controlando uma cor primária (vermelho, verde e azul), o programa gradualmente aumenta a intensidade de uma cor enquanto mantém as outras desligadas, usando analogWrite() para controlar a intensidade (0-255) e um pequeno delay para criar uma transição suave. O resultado é um LED que cicla continuamente entre as três cores primárias.

![Led RGB trocando de cores](assets/LedRGB.gif)

# Conclusão

Com essa atividade, foi possível compreender o funcionamento básico do Led utilizando Arduino e sua implementação em protoboard. O projeto demonstrou a importância do resistor para proteção do LED e o controle simples através do pino digital 13, permitindo criar um circuito básico de pisca LED com código Arduino.