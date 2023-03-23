# AVR ATmega 328P

Block Diagram:

```mermaid
graph TD;
  AVR[AVR CPU];
  EEPROM[EEPROM];
  AD[A/D Converter];
  AVCC[AVCC];
  AREF[AREF];
  GND[GND];
  ADC["ADC[6...7]"];
  RESET[RESET];
  PORTC["PORT C (7)"]
  PC["PC[0...6]"]
  DEBUG[debugWire];
  DATA[DATABUS]
  LOGIC[PROGRAM LOGIC];
  FLASH[Flash];
  SRAM[SRAM];
  COMP[Analog Comparator];
  PORTD["PORT D (8)"];
  PD["PD[0...7]"];
  BAND[Internal Bandgap];
  TWI[TWI];

  AVCC --- AD;
  AREF --- AD;
  GND --- AD;
  AD --- ADC;
  AD --- RESET;
  PORTC --- RESET;
  PORTC --- PC;
  RESET --- DEBUG;
  PORTC --- DEBUG;
  PC --- DEBUG;
  AD --- DEBUG;
  AVR --- DATA;
  AD --- DATA;
  EEPROM --- DATA;
  DEBUG --- LOGIC;
  AVR --- SRAM;
  AVR --- FLASH;
  PORTD --- PD;
  PORTD --- COMP;
  PD --- COMP;
  BAND --- COMP;
  BAND --- AD;
  PORTD --- DATA;
  TWI --- DATA;
  TWI --- PORTC;

```