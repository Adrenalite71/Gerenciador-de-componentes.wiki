# 🧩 Como Criar o Seu Próprio Pack

Para que um pacote de componentes seja processado corretamente pelo motor do aplicativo sem gerar quebras de layout, a estrutura do arquivo JSON deve seguir regras estritas de formatação.

📌 REGRAS OBRIGATÓRIAS
─────────────────────
1. Part Number Único: A chave principal deve ser o número de peça em letras
   MINÚSCULAS (ex: "1n4007", "irf3205pbf", "lm324adr").

2. Imutabilidade de Chaves: As chaves internas do JSON (ex: "Categoria", "Tipo")
   NÃO podem conter o caractere dois-pontos (:) e NÃO podem ser traduzidas.

3. Valores não aplicáveis: Preencher como string vazia "" ou hífen "-".

4. A chave "Categoria" é OBRIGATÓRIA em todos os componentes.

================================

──────────────────────────────────────
TRANSISTOR
──────────────────────────────────────
{
    "Categoria": "Transistor",
    "Tipo": "BJT | MOSFET | Darlington | IGBT",
    "Polaridade": "NPN | PNP | Canal N | Canal P | -",
    "Encapsulamento": "texto livre (ex: TO-220, TO-247, SOT-23)",
    "Tensão Máx (VCEO/VDS)": "texto livre (ex: 600V)",
    "Corrente Máx (IC/ID)": "texto livre (ex: 40A)"
}

Regras:
  - Se Tipo = "IGBT", Polaridade deve ser "-"
  - Se Tipo = "BJT" ou "Darlington", Polaridade = "NPN" ou "PNP"
  - Se Tipo = "MOSFET", Polaridade = "Canal N" ou "Canal P"

Exemplo real:
{
    "ikw40n120h3": {
        "Categoria": "Transistor",
        "Tipo": "IGBT",
        "Polaridade": "-",
        "Encapsulamento": "TO-247",
        "Tensão Máx (VCEO/VDS)": "1200V",
        "Corrente Máx (IC/ID)": "40A"
    }
}


──────────────────────────────────────
CI (CIRCUITO INTEGRADO)
──────────────────────────────────────
{
    "Categoria": "CI (Circuito Integrado)",
    "Família": "Analógico | Digital | Microcontrolador | Driver/Potência | Comunicação | Memória | Outro",
    "Função": "(depende da Família — ver opções abaixo)",
    "Tensão de Oper. (V)": "texto livre (ex: 3.3V, 5V a 32V)",
    "Número de Pinos": "texto livre (ex: 8, 14, 80)",
    "Encapsulamento": "texto livre (ex: PDIP-8, SOIC-14, LQFP-80)"
}

Opções de "Função" por "Família":
  Analógico        → Amp-Op, Timer, Regulador de Tensão, Comparador, Referência de Tensão, Outro
  Digital          → Porta Lógica, Flip-Flop, Shift Register, Contador, Outro
  Microcontrolador → MCU 8-bit, MCU 16-bit, MCU 32-bit, DSP, Outro
  Driver/Potência  → Gate Driver, Ponte H / Motor, Display Driver, Outro
  Comunicação      → Transceptor (RS-485/CAN/etc), Expansor de I/O, Isolador Digital, Outro
  Memória          → EEPROM, Flash, SRAM, Outro
  Outro            → Específico/Outro

Exemplo real:
{
    "ir2110pbf": {
        "Categoria": "CI (Circuito Integrado)",
        "Família": "Driver/Potência",
        "Função": "Gate Driver",
        "Tensão de Oper. (V)": "10V a 20V",
        "Número de Pinos": "14",
        "Encapsulamento": "PDIP-14"
    }
}


──────────────────────────────────────
SENSOR
──────────────────────────────────────
{
    "Categoria": "Sensor",
    "Tipo": "Temp/Umidade | Distância/Ultrassom | Presença/PIR | Acelerômetro/Giro | Tensão/Corrente | Indutivo | Capacitivo | Fotoelétrico | Outro",
    "Sinal de Interface": "NPN | PNP | One-Wire | I2C | SPI | Analógico | Digital (Pulse) | Digital (High/Low) | UART | Outro",
    "Estado do Contato": "NA | NF | NA+NF | -",
    "Tensão de Operação (V)": "texto livre (ex: 5V, 3.3V a 5V)",
    "Corrente Máx (mA)": "texto livre (ex: 15mA)"
}

Regras:
  - "Estado do Contato" só se aplica quando "Sinal de Interface" = "NPN" ou "PNP"
  - Para outros sinais, usar "-"

Exemplo real:
{
    "acs758lcb-100b-pff-t": {
        "Categoria": "Sensor",
        "Tipo": "Tensão/Corrente",
        "Sinal de Interface": "Analógico",
        "Estado do Contato": "-",
        "Tensão de Operação (V)": "3.3V a 5.5V",
        "Corrente Máx (mA)": "13.5mA"
    }
}


──────────────────────────────────────
OPTOACOPLADOR
──────────────────────────────────────
{
    "Categoria": "Optoacoplador",
    "Tipo de Saída": "Fototransistor | Fotodarlington | Fototriac (Zero-Cross) | Fototriac (Random) | Saída Lógica/Rápida | Outro",
    "Canais": "1 (Simples) | 2 (Duplo) | 4 (Quádruplo) | Outro",
    "Isolação (kVrms)": "texto livre (ex: 5.0 kV)",
    "Encapsulamento": "texto livre (ex: DIP-4, DIP-8)"
}

Exemplo real:
{
    "pc817": {
        "Categoria": "Optoacoplador",
        "Tipo de Saída": "Fototransistor",
        "Canais": "1 (Simples)",
        "Isolação (kVrms)": "5.0 kV",
        "Encapsulamento": "DIP-4"
    }
}


──────────────────────────────────────
DIODO
──────────────────────────────────────
{
    "Categoria": "Diodo",
    "Tipo": "Retificador | Schottky | Zener | Sinal",
    "Encapsulamento": "DO-41 (PTH) | DO-201 (PTH) | DO-35 (PTH) | SMA (SMD) | SMB (SMD) | SMC (SMD) | SOD-123 (SMD) | Outro",
    "Tensão Máx (V)": "texto livre (ex: 1000V)",
    "Corrente Máx (A)": "texto livre (ex: 1A)"
}

Exemplo real:
{
    "1n4007": {
        "Categoria": "Diodo",
        "Tipo": "Retificador",
        "Encapsulamento": "DO-41 (PTH)",
        "Tensão Máx (V)": "1000V",
        "Corrente Máx (A)": "1A"
    }
}


──────────────────────────────────────
PONTE RETIFICADORA
──────────────────────────────────────
{
    "Categoria": "Ponte Retificadora",
    "Fases": "Monofásica | Trifásica",
    "Encapsulamento": "KBP (PTH) | GBJ (PTH) | KBPC (Metal Quadrado) | WOG (Redondo) | MBS (SMD) | ABS (SMD)",
    "Tensão Máx (V)": "texto livre (ex: 1000V)",
    "Corrente Máx (A)": "texto livre (ex: 25A)"
}

Exemplo real:
{
    "gbj2510-f": {
        "Categoria": "Ponte Retificadora",
        "Fases": "Monofásica",
        "Encapsulamento": "GBJ (PTH)",
        "Tensão Máx (V)": "1000V",
        "Corrente Máx (A)": "25A"
    }
}


──────────────────────────────────────
RELÉ
──────────────────────────────────────
{
    "Categoria": "Relé",
    "Tipo": "Eletromecânico | Estado Sólido (SSR) | Reed | Módulo | Outro",
    "Tipo de Contato": "SPDT (1 Reversível) | DPDT (2 Reversíveis) | SPST-NO (1 NA) | SPST-NC (1 NF) | Outro",
    "Tensão da Bobina (V)": "texto livre (ex: 12V)",
    "Corrente Máx dos Contatos (A)": "texto livre (ex: 10A)"
}

Exemplo real:
{
    "alfg2pf12": {
        "Categoria": "Relé",
        "Tipo": "Eletromecânico",
        "Tipo de Contato": "SPST-NO (1 NA)",
        "Tensão da Bobina (V)": "12V",
        "Corrente Máx dos Contatos (A)": "31A"
    }
}


──────────────────────────────────────
MÓDULO
──────────────────────────────────────
{
    "Categoria": "Módulo",
    "Tipo de Módulo": "Driver de Motor | Relé/Comutação | Comunicação (RF/WiFi) | Conversor DC-DC | Display | Áudio | Outro",
    "CI Principal": "texto livre (ex: ESP32-D0WD, L298N)",
    "Tensão de Alim. (V)": "texto livre (ex: 3.3V, 5V a 35V)",
    "Função/Aplicação": "texto livre (ex: Controle Ponte H Motores DC)"
}

Exemplo real:
{
    "esp-wroom-32d": {
        "Categoria": "Módulo",
        "Tipo de Módulo": "Comunicação (RF/WiFi)",
        "CI Principal": "ESP32-D0WD",
        "Tensão de Alim. (V)": "3.3V",
        "Função/Aplicação": "Comunicação WiFi e Bluetooth para monitoramento remoto"
    }
}


──────────────────────────────────────
RESISTOR PTH
──────────────────────────────────────
{
    "Categoria": "Resistor PTH",
    "Método de Entrada": "Entrada Direta",
    "Resistência (ex: 10k)": "texto livre (ex: 10R, 4k7, 100k)",
    "Tolerância (ex: 5%)": "texto livre (ex: 5%, 1%)",
    "Potência / Tamanho": "texto livre (ex: 1/4W, 5W / Cimento)"
}

Regras:
  - "Método de Entrada" deve ser SEMPRE "Entrada Direta" nos packs

Exemplo real:
{
    "sqp500jb-10r": {
        "Categoria": "Resistor PTH",
        "Método de Entrada": "Entrada Direta",
        "Resistência (ex: 10k)": "10R",
        "Tolerância (ex: 5%)": "5%",
        "Potência / Tamanho": "5W / Cimento"
    }
}


──────────────────────────────────────
RESISTOR SMD
──────────────────────────────────────
{
    "Categoria": "Resistor SMD",
    "Código SMD": "texto livre (ex: 1002, 4701)",
    "Tolerância (ex: 1%)": "texto livre (ex: 1%, 5%)",
    "Encapsulamento (ex: 0805)": "texto livre (ex: 0402, 0603, 0805, 1206)"
}

Exemplo real:
{
    "rc1206fr-0710kl": {
        "Categoria": "Resistor SMD",
        "Código SMD": "1002",
        "Tolerância (ex: 1%)": "1%",
        "Encapsulamento (ex: 0805)": "1206"
    }
}


──────────────────────────────────────
CAPACITOR PTH
──────────────────────────────────────
{
    "Categoria": "Capacitor PTH",
    "Tipo": "Eletrolítico | Cerâmico | Poliéster | Tântalo | Mica | Filme | Outro",
    "Capacitância (ex: 100nF)": "texto livre (ex: 10µF, 100nF, 470pF)",
    "Tensão Máx (ex: 50V)": "texto livre (ex: 50V, 1100V)",
    "Encapsulamento/Tipo": "texto livre (ex: Radial, Radial Boxed (4 pinos))"
}

Exemplo real:
{
    "b32778g0306k000": {
        "Categoria": "Capacitor PTH",
        "Tipo": "Filme",
        "Capacitância (ex: 100nF)": "30µF",
        "Tensão Máx (ex: 50V)": "1100V",
        "Encapsulamento/Tipo": "Radial Boxed (4 pinos)"
    }
}


──────────────────────────────────────
CAPACITOR SMD
──────────────────────────────────────
{
    "Categoria": "Capacitor SMD",
    "Código SMD": "texto livre (ex: 104, 10µF)",
    "Tensão Máx (ex: 50V)": "texto livre (ex: 16V, 50V)",
    "Encapsulamento/Tipo": "texto livre (ex: 0805 / Cerâmico Multicamada (MLCC))"
}

Exemplo real:
{
    "cl31b106kohvpne": {
        "Categoria": "Capacitor SMD",
        "Código SMD": "10µF",
        "Tensão Máx (ex: 50V)": "16V",
        "Encapsulamento/Tipo": "1206 / Cerâmico Multicamada (MLCC)"
    }
}


──────────────────────────────────────
INDUTOR
──────────────────────────────────────
{
    "Categoria": "Indutor",
    "Indutância (ex: 10µH)": "texto livre (ex: 100µH, 10mH)",
    "Corrente Máx (ex: 2A)": "texto livre (ex: 15.3A)",
    "Encapsulamento": "texto livre (ex: PTH Toroidal, SMD 1210)"
}

Exemplo real:
{
    "2300ht-100-h-rc": {
        "Categoria": "Indutor",
        "Indutância (ex: 10µH)": "100µH",
        "Corrente Máx (ex: 2A)": "15.3A",
        "Encapsulamento": "PTH Toroidal"
    }
}
