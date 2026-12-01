# Atendimento do Professor

## Terças e quintas. Professor de horário parcial. Nesses 2 dias, podem contar comigo!

# Semana 08a - Sistema de disparo de atuadores

## Impactos no seu Projeto

* Usar o botões minimalistas e multifunções;
* Usar botões touch ao invés de push buttons;
* Entender a importância do UML;
* Entendimento do sono profundo do ESP32.

# Problema:

#### Seu projeto pode ser conectado numa bateria ao invés da energia de uma tomada? Como fazer isso?

#### O cliente deseja conhecer o fluxo de comunicação durante o funcionamento do seu projeto. Como explicar de forma lúdica? UML!

---
# Usando Botões Touch

Você sabia que o ESP32 possui pinos GPIO (General Propouse Input Output) que atuam como botões **touch**?

E você pode assim substituir os seus botões da caixinha e colocar um papel alumínio de fora ou uma chapinha de refrigerante recortada. Passe Bombril para remover a tinta da lata;

Os 10 pinos capacitivos que detectam o toque no ESP32 são:

1) T0 (GPIO4)
2) T1 (GPIO0)
3) T2 (GPIO2)
4) T3 (GPIO15)
5) T4 (GPIO13)
6) T5 (GPIO12)
7) T6 (GPIO14)
8) T7 (GPIO27)
9) T8 (GPIO33)
10) T9 (GPIO32)

Você só precisa usar o comando **touchRead(TOUCH_PIN)** para ler o sensibilidade do toque. Valor de **touchRead** próximo de 10 estão detectando o toque. Próximos de 90, estão sem toque.

## Exemplo de Código:

```
#define TOUCH_PIN T8  // GPIO33

int threshold = 20;      // Limiar para detecção de toque
unsigned long previousMillis = 0; // Armazena o último tempo em que o touch foi lido
const long interval = 100; // Intervalo em milissegundos para leituras

void setup() {
  Serial.begin(115200);
  Serial.println("Inicializando Touch no ESP32...");
}

void loop() {
  // Verifica o tempo atual
  unsigned long currentMillis = millis();

  // Se o intervalo tiver passado, faz a leitura do sensor
  if (currentMillis - previousMillis >= interval) {
    previousMillis = currentMillis; // Atualiza o último tempo de execução

    // Ler o valor do sensor capacitivo
    int touchValue = touchRead(TOUCH_PIN);

    // Imprimir o valor no monitor serial
    Serial.print("Touch Value: ");
    Serial.println(touchValue);

    // Verificar se o valor está abaixo do limiar
    if (touchValue < threshold) {
      Serial.println("Toque detectado!");
    }
  }
}

```

Dicas importante: caso o seu ESP32 esteja detectando valores malucos do pino no modo touch e você não está encostando no pino, faça uma leitura de 10 amostras no void setup(), tire a média e salve esse valor. Depois você pode que o usuário colocar o dedo no pino e tire +10 amostras e calcule novamente a média. Agora é só fazer o algorimo ignorar a média do valor quando inativo e considerar valores próximos da média quando ativo.

---
# Fazendo seu ESP32 Dormir

O sono profundo reduz o consumo enquanto o ESP32 aguarda um evento de despertar. O tempo máximo disponível depende do modelo e da configuração; a duração prática também depende da alimentação.

O exemplo a seguir mantém um LED aceso por 3 segundos e coloca o ESP32 em sono profundo por 7 segundos.

Ao despertar do sono profundo, o ESP32 reinicia e executa novamente o `setup()`. O `loop()` pode ser usado normalmente enquanto a placa estiver acordada; neste exemplo, a placa volta a dormir antes de alcançá-lo.

No modo **sono profundo**, as varáveis da RAM são reiniciada a cada vez que o ESP32 acordar. Portanto, prepare seu código para "perder" dados no modo sono profundo.

O consumo em sono profundo depende do modelo do ESP32, das configurações e dos componentes da placa de desenvolvimento, como reguladores e LEDs. Confira o datasheet e meça a corrente da sua montagem antes de estimar a autonomia da bateria.


## Código 1: Faz um LED acender por 3s e hibernar por 7s

```
#define LED_PIN 2 // GPIO onde o LED está conectado

void setup() {
  Serial.begin(115200);

  // Configuração do LED como saída
  pinMode(LED_PIN, OUTPUT);

  // Acender o LED para indicar atividade
  digitalWrite(LED_PIN, HIGH);
  Serial.println("ESP32 despertou! LED ligado por 3 segundos.");

  // Variáveis para controlar o tempo usando millis()
  unsigned long startMillis = millis(); // Registrar o momento inicial
  unsigned long currentMillis;

  // Manter o LED aceso por 3 segundos
  while (true) {
    currentMillis = millis();
    if (currentMillis - startMillis >= 3000) { // 3 segundos (3000 ms)
      break; // Sai do loop após 3 segundos
    }
  }

  // Apagar o LED
  digitalWrite(LED_PIN, LOW);
  Serial.println("LED desligado. Indo para sono profundo...");

  // Configurar sono profundo por 7 segundos
  esp_sleep_enable_timer_wakeup(7 * 1000000); // 7 segundos em microsegundos
  esp_deep_sleep_start();
}

void loop() {
  // Nunca será utilizado no modo sono profundo.
}

```

---
## Código 2: Publicação no broker local e sono profundo

Neste exemplo, o ESP32 lê um botão, encaminha seu estado ao broker MQTT local e depois entra em sono profundo. Ao acordar, reinicia e repete o processo.

### Preparação

1. Coloque o arquivo **`inteli_broker.h`**, fornecido pelo professor para a T29, na mesma pasta do sketch `.ino`. Ele já contém as configurações de conexão; não é necessário colocar credenciais no `.ino`.
2. Instale a biblioteca **PubSubClient, de Nick O’Leary**, pelo Gerenciador de Bibliotecas da Arduino IDE. A biblioteca `WiFi.h` acompanha o suporte ao ESP32.
3. Escolha um ID livre dentro da faixa do seu grupo. O valor `222` é apenas um exemplo; não use o mesmo ID em duas placas ao mesmo tempo.
4. Ligue um botão entre o **GPIO 33** e o **GND**. Como usamos `INPUT_PULLUP`, o valor lido é `LOW` quando pressionado e `HIGH` quando solto.

O professor enviará no canal privado de cada grupo os dados da sua instância, incluindo **endereço do editor, endereço do dashboard, usuário, senha exclusiva e faixa de IDs**. Cada grupo deve configurar o próprio Node-RED para receber e exibir os dados de seu dispositivo. O notebook acessa preferencialmente a rede do Inteli; o ESP32 se conecta à rede IoT da sala.

```cpp
#include "inteli_broker.h"  // Arquivo fornecido pelo professor.
#include <esp_sleep.h>

const int ID_DISPOSITIVO = 222; // Substitua por um ID livre da faixa do grupo.
const int PINO_BOTAO = 33;
const unsigned long TEMPO_ACORDADO_MS = 6000;
const uint64_t TEMPO_SONO_US = 5ULL * 1000000ULL;

void setup() {
  Serial.begin(115200);
  pinMode(PINO_BOTAO, INPUT_PULLUP);

  // Conecta o ESP32 ao Wi-Fi e ao broker usando o cabeçalho da turma.
  InteliBroker.begin(ID_DISPOSITIVO);

  int botaoPressionado = (digitalRead(PINO_BOTAO) == LOW) ? 1 : 0;
  Serial.printf("Botão pressionado: %d\n", botaoPressionado);

  // Adiciona a leitura à próxima mensagem periódica de telemetria.
  InteliBroker.send("botao", botaoPressionado);

  // Mantém o cliente ativo por tempo suficiente para a publicação periódica.
  unsigned long inicio = millis();
  while (millis() - inicio < TEMPO_ACORDADO_MS) {
    InteliBroker.loop();
    delay(10);
  }

  Serial.println("Período de publicação encerrado. Indo dormir por 5 segundos.");
  Serial.flush();
  esp_sleep_enable_timer_wakeup(TEMPO_SONO_US);
  esp_deep_sleep_start();
}

void loop() {
  // Neste exemplo, o ESP32 entra em sono profundo antes de chegar aqui.
}
```

O cabeçalho da semana 05 publica aproximadamente a cada **5 segundos** quando está conectado. `InteliBroker.send()` apenas prepara o campo adicional; `InteliBroker.loop()` mantém a conexão e executa a publicação periódica. O intervalo acordado de 6 segundos começa **após a conexão**. Se a conexão inicial demorar, a primeira publicação pode ocorrer logo no início desse intervalo, e uma publicação adicional pode ocorrer antes do sono. O campo `botao` é limpo após a tentativa de publicação e só aparece na mensagem que o contém; as demais incluem a telemetria padrão.

O tópico segue `inteli/iot/<ID>/telemetria`. Para o ID 222, por exemplo, o tópico é `inteli/iot/222/telemetria` e uma mensagem pode ser:

```json
{"device":222,"seq":1,"rssi":-65,"uptime_ms":5300,"reconnects":1,"botao":1}
```

Os valores são ilustrativos. No Node-RED, o grupo deve assinar o tópico do próprio dispositivo, interpretar o JSON e apresentar o campo `botao`. Uma mensagem sem esse campo não é uma nova leitura do botão. O cabeçalho também envia `rssi` e outros dados de telemetria.

**Atenção:** a biblioteca não informa ao sketch se o broker recebeu a mensagem. Aguardar o intervalo não garante a entrega; verifique as mensagens no Node-RED. Caso a conexão caia ou haja reinício durante uma tentativa, o valor pode não chegar. O tempo total de cada ciclo inclui conexão, período acordado e sono. Ao despertar, o ESP32 reinicia e a contagem `seq` do cabeçalho recomeça; não a interprete como uma sequência contínua entre ciclos.


---
# Entendendo o UML

A Unified Modeling Language (UML) é uma linguagem de modelagem visual padronizada que fornece uma maneira versátil, flexível e amigável de visualizar o design de um sistema. 

Com o UML, é possível especificar, visualizar, construir e documentar artefatos de sistemas de software. 

O UML oferece uma variedade de diagramas e vamos focar no Diagrama de Sequência: é um tipo de diagrama de interação que mostra como os objetos interagem em um determinado cenário de tempo. Ele ilustra a sequência de mensagens trocadas entre os objetos e são essenciais para modelar interações dinâmicas em sistemas de software. 

Vamos representar o fluxo do **Código 2**. O broker recebe a publicação e a encaminha aos clientes inscritos no tópico; o Node-RED configura a visualização dos dados.

### Diagrama de sequência: publicação e sono profundo

```mermaid
sequenceDiagram
    participant E as ESP32
    participant B as Botão
    participant M as Broker Mosquitto
    participant N as Node-RED
    E->>E: setup e conexão Wi-Fi/MQTT
    E->>B: Lê estado do botão
    B-->>E: Pressionado ou solto
    E->>E: Prepara campo botao com send
    E->>M: Publica telemetria via loop
    M-->>N: Encaminha mensagem ao inscrito
    N->>N: Processa JSON e exibe valor
    E->>E: Entra em sono profundo
    Note over E: Ao acordar, reinicia e executa setup
```

O diagrama apresenta o caminho esperado quando há conexão. Ele não garante que todas as mensagens sejam recebidas: o ESP32 pode perder a conexão ou dormir após uma tentativa de envio. A conexão e a reconexão são tratadas pelo `inteli_broker.h`; a exibição no dashboard depende da configuração feita pelo grupo.

### Analisando um fluxo incompleto

Imagine um diagrama que mostre apenas a leitura do botão e a entrada em sono profundo. Discuta com o grupo:

- Onde aparecem a conexão Wi-Fi e a conexão MQTT?
- Como a leitura chega ao broker e ao Node-RED?
- O que pode acontecer se o ESP32 dormir antes da publicação?
- O que acontece quando o ESP32 acorda?
- O diagrama diferencia uma tentativa de publicação da confirmação de recebimento?

### Problemas comuns em diagramas incompletos

* Omitir participantes ou mensagens importantes para entender o cenário.
* Não representar a ordem entre a leitura, a publicação e o sono profundo.
* Tratar o broker como se fosse o próprio dashboard.
* Afirmar que a mensagem foi recebida sem evidência de entrega.
* Esquecer que, após despertar, o ESP32 reinicia e executa novamente o `setup()`.
* Deixar de indicar que a conexão e a configuração do Node-RED influenciam a visualização dos dados.

## Livro: UML essencial : um breve guia para linguagem padrão, autor Martin Fowler
### Disponível na biblioteca virtual.

![Livro](https://github.com/agodoi/m04-semana08a/blob/main/imgs/UML%20Essencial.png)

# Dinâmica em grupo

Turma, seu grupo foi encarregado de evoluir um projeto IoT. O ESP32 precisa ficar acordado por 10s e hibernar por +10s.


1) Tenha um display com o aviso "Botão X liga LED". Essa mensagem deve aparecer enquanto o ESP32 está acordado;
3) Tenha uma entrada touch para ligar o LED e uma msg dizendo que o LED ligou;
4) Mantenha o LED ligado até que o outra entrada touch seja tocada para desligar o LED (dentro do prazo de acordado);
5) Imprima uma msg dizendo que o LED foi desligado;
6) Coloque o ESP32 para dormir por 10s;
7) Ao retornar, o usuário tem 10s para ligar e desligar o LED usando botões touch;
8) Desenvolva um UML sequencial para explicar seu algoritmo.
9) Haverá uma votção para o melhor grupo que ganhará um prêmio: uma volta dentro do Inteli no Fusca como passageiro.

![Fusca](https://github.com/agodoi/m04-semana08/blob/main/imgs/fusca.jpg)
