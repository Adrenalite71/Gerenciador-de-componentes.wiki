# 🧩 Como Criar o Seu Próprio Pack

Para que um pacote de componentes seja processado corretamente pelo motor do aplicativo sem gerar quebras de layout, a estrutura do arquivo JSON deve seguir regras estritas de formatação.

### 📌 Regras Obrigatórias

1. **Part Number Único:** A chave principal de cada objeto deve ser o número de peça exato em letras minúsculas (ex: `1n4007`, `irf3205pbf`).
2. **Imutabilidade de Chaves:** As chaves internas do JSON (ex: `"Categoria"`, `"Tipo"`) representam variáveis associadas diretamente à interface do sistema. Elas **NÃO** podem conter o caractere dois-pontos (`:`) e **NÃO** podem ser traduzidas.
3. **Valores não aplicáveis:** Se uma informação não se aplica, o valor deve ser preenchido como string vazia `""` ou hífen `"-"`.

---

### 🗂️ Esquemas JSON por Categoria

1. Transistor

{
    "Categoria": "Transistor",
    "Tipo": "BJT, MOSFET, Darlington, ou IGBT",
    "Polaridade": "NPN, PNP, Canal N, Canal P, ou -",
    "Encapsulamento": "text",
    "Tensão Máx (VCEO/VDS)": "text",
    "Corrente Máx (IC/ID)": "text"
}

2. CI (Circuito Integrado)

{
    "Categoria": "CI (Circuito Integrado)",
    "Família": "Analógico, Digital, Microcontrolador, Driver/Potência, Comunicação, Memória, ou Outro",
    "Função": "MCU 8-bit, DSP, Gate Driver, Amp-Op, Timer, etc.",
    "Tensão de Oper. (V)": "text",
    "Número de Pinos": "text",
    "Encapsulamento": "text"
}

3. Sensor

{
    "Categoria": "Sensor",
    "Tipo": "Temp/Umidade, Distância/Ultrassom, Presença/PIR, Tensão/Corrente, Indutivo, Capacitivo, Fotoelétrico, ou Outro",
    "Sinal de Interface": "NPN, PNP, One-Wire, I2C, SPI, Analógico, Digital (Pulse), ou Outro",
    "Estado do Contato": "NA, NF, NA+NF, ou -",
    "Tensão de Operação (V)": "text",
    "Corrente Máx (mA)": "text"
}

4. Optoacoplador

{
    "Categoria": "Optoacoplador",
    "Tipo de Saída": "Fototransistor, Fotodarlington, Fototriac (Zero-Cross), Fototriac (Random), ou Outro",
    "Canais": "1 (Simples), 2 (Duplo), 4 (Quádruplo), ou Outro",
    "Isolação (kVrms)": "text",
    "Encapsulamento": "text"
}

5. Diodo

{
    "Categoria": "Diodo",
    "Tipo": "Retificador, Schottky, Zener, ou Sinal",
    "Encapsulamento": "DO-41 (PTH), SMA (SMD), SOD-123 (SMD), ou Outro",
    "Tensão Máx (V)": "text",
    "Corrente Máx (A)": "text"
}

6. Ponte Retificadora

{
    "Categoria": "Ponte Retificadora",
    "Fases": "Monofásica ou Trifásica",
    "Encapsulamento": "KBP (PTH), GBJ (PTH), KBPC, MBS (SMD), ou ABS (SMD)",
    "Tensão Máx (V)": "text",
    "Corrente Máx (A)": "text"
}

7. Relé

{
    "Categoria": "Relé",
    "Tipo": "Eletromecânico, Estado Sólido (SSR), Reed, Módulo, ou Outro",
    "Tipo de Contato": "SPDT (1 Reversível), DPDT (2 Reversíveis), SPST-NO (1 NA), SPST-NC (1 NF), ou Outro",
    "Tensão da Bobina (V)": "text",
    "Corrente Máx dos Contatos (A)": "text"
}

8. Módulo

{
    "Categoria": "Módulo",
    "Tipo de Módulo": "Driver de Motor, Relé/Comutação, Comunicação (RF/WiFi), Conversor DC-DC, Display, ou Outro",
    "CI Principal": "text",
    "Tensão de Alim. (V)": "text",
    "Função/Aplicação": "text"
}

9. Resistores

// Resistor PTH
{
    "Categoria": "Resistor PTH",
    "Método de Entrada": "Entrada Direta",
    "Resistência (ex: 10k)": "text",
    "Tolerância (ex: 5%)": "text",
    "Potência / Tamanho": "text"
}

// Resistor SMD
{
    "Categoria": "Resistor SMD",
    "Código SMD": "text",
    "Tolerância (ex: 1%)": "text",
    "Encapsulamento (ex: 0805)": "text"
}

10. Capacitores

// Capacitor PTH
{
    "Categoria": "Capacitor PTH",
    "Tipo": "Eletrolítico, Cerâmico, Poliéster, Tântalo, Mica, Filme, ou Outro",
    "Capacitância (ex: 100nF)": "text",
    "Tensão Máx (ex: 50V)": "text",
    "Encapsulamento": "text"
}

// Capacitor SMD
{
    "Categoria": "Capacitor SMD",
    "Código SMD": "text",
    "Tensão Máx (ex: 50V)": "text",
    "Encapsulamento/Tipo": "text"
}

11. Indutor

{
    "Categoria": "Indutor",
    "Indutância (ex: 10µH)": "text",
    "Corrente Máx (ex: 2A)": "text",
    "Encapsulamento": "text"
}

