# README — Pentest do Web Server no ESP32

## 1) Contextualização

Este documento apresenta uma análise estática de segurança de um servidor web implementado em ESP32, com foco na identificação de vulnerabilidades e na proposição de contramedidas. O objetivo é examinar o código do exemplo didático e identificar potenciais vetores de ataque sem executá-lo (análise de código-fonte). Neste cenário, o ESP32 atua como um web server na rede Wi-Fi local, oferecendo uma interface web com botões para controlar LEDs conectados aos pinos GPIO 26 e 27.

Embora funcional, o código apresenta vulnerabilidades relacionadas à falta de mecanismos de proteção. Nesta análise, foram identificados dois principais vetores de ataque baseados na inspeção do código-fonte.

O próprio HTML que o ESP32 envia coloca links do tipo `href="/26/on"` nos botões.

**Problema:** fica muito fácil “chutar” as rotas e automatizar isso.

### 3.4 HTTP e foco em rede local (sem canal protegido)

O web server fica na porta 80 (`WiFiServer server(80)`), então a comunicação é HTTP “normal” (sem proteção no transporte).

O autoestudo do NIST fala que a comunicação entre quem autentica e quem verifica **deveria ser por um canal protegido e autenticado** para evitar espionagem e ataques do tipo man‑in‑the‑middle.

### 3.5 Possível DoS por requisições repetidas / consumo de recurso

O código vai acumulando o header inteiro em uma `String` (`header += c`) enquanto o cliente está conectado.
Mesmo tendo timeout, dá para incomodar a disponibilidade do dispositivo abrindo muitas conexões/requisições.

## 4) Relatório de possíveis ataques (2 ataques diferentes)

## Ataque 1 — Controle não autorizado do dispositivo (sem login)

### O que é

Basicamente: se alguém entra na mesma rede do ESP32 e descobre o IP, consegue controlar os GPIOs (ligar/desligar) só chamando as URLs.

Isso acontece porque o código ativa as saídas quando detecta strings no header como `"GET /26/on"`, `"GET /26/off"`, etc.

O próprio tutorial mostra que, ao clicar no botão para ligar o GPIO 26, o ESP32 recebe uma requisição na URL `/26/on`.

### Passo-a-passo

1. **Descobrir a rede** onde o ESP32 está conectado.
2. **Conectar na mesma rede Wi‑Fi** (ex.: rede do laboratório).
3. **Descobrir o IP do ESP32** (no teste do tutorial dá pra ver no Serial Monitor que ele imprime o IP; em um ataque real o cara tentaria achar por varredura de rede).
4. **Acessar no navegador**: abrir `http://IP_DO_ESP32/` e ver a página com botões.
5. **Enviar comando**:
   * clicar no botão, ou
   * chamar direto `http://IP_DO_ESP32/26/on` (ou `/26/off`, `/27/on`, `/27/off`).

### Probabilidade

**Alta.**
Justificativa: não precisa senha/credencial, só estar na rede e achar o IP. O sistema foi feito pra ser acessado por browser e o tutorial mostra essa lógica funcionando.

### Impacto

**Alto.**
Justificativa: no exemplo é “só LED”, mas na prática GPIO pode estar ligado a coisas mais importantes (atuadores, relés, etc.). Mesmo só com LED, ainda é **controle não autorizado** do dispositivo.

### Risco (resultado)

**Risco: Alto** (porque é fácil e direto de fazer + impacto pode ser relevante dependendo do uso).

## Ataque 2 — DoS simples (derrubar ou travar o web server do ESP32)

### O que é

A ideia do DoS é “atrapalhar” a disponibilidade do servidor, fazendo ele gastar recursos com várias requisições/conexões.

O código:

* fica lendo caractere por caractere,
* escreve no Serial (`Serial.write(c)`),
* e vai juntando tudo em `header += c`.

Depois ele limpa o header e fecha a conexão (`header = ""; client.stop();`), mas nada impede alguém de repetir isso muitas vezes.

### Passo-a-passo

1. Entrar na mesma rede do ESP32.
2. Descobrir o IP (igual ao ataque 1).
3. Abrir a página do ESP32 em várias abas/dispositivos e ficar atualizando (F5) muitas vezes.
4. Observar se começa a ficar lento / travar / parar de responder (dependendo do ambiente).
5. Se estiver usando Serial Monitor, provavelmente vai dar bastante saída por causa do log dos bytes recebidos.

### Probabilidade

**Média.**
Justificativa: dá pra fazer, mas precisa insistir mais (spam de requisição) e depende dos limites do ambiente.

### Impacto

**Médio.**
Justificativa: “só” derruba o acesso ao painel/controle (perda de disponibilidade). Não é o mesmo impacto do controle direto, mas ainda é ruim.

### Risco (resultado)

**Risco: Médio** (porque é mais trabalhoso e o impacto é mais de disponibilidade).

## 5) Tabela consolidada de riscos

| Título do Ataque                                             | Probabilidade | Impacto | Risco     |
| ------------------------------------------------------------ | ------------- | ------- | --------- |
| **Controle não autorizado (sem login) via /26/on, /26/off…** | Alta          | Alto    | **Alto**  |
| **DoS simples (muitas requisições/conexões no web server)**  | Média         | Médio   | **Médio** |

## 6) Ideias de contramedidas

### 6.1 Colocar autenticação de verdade

O autoestudo do NIST fala que biometria, quando usada, **deveria ser parte de autenticação multifator** (ex.: algo que você tem + biometria) e também menciona a necessidade de canal protegido/autenticado em vários casos.

### 6.2 Usar canal protegido quando tiver autenticação/dados sensíveis

O autoestudo do NIST reforça que a comunicação entre “claimant” e “verifier” deve ser via **authenticated protected channel** pra reduzir risco de MitM/eavesdropping.

### 6.3 Se for usar impressão digital (como MFA), entender o hardware

O tutorial do sensor de digital comenta que módulos têm **memória FLASH** pra armazenar digitais e usam **TTL serial/UART**; também fala de FAR/FRR como métricas do sensor. Então, como contramedida, seria possível adicionar um “bloqueio” local pra só liberar o controle se o usuário passar na biometria.

## 7) (Ir além) Registro da montagem / evidências

- Link do youtube: [https://youtube.com/shorts/E1-FKJS24k4](https://youtube.com/shorts/E1-FKJS24k4)