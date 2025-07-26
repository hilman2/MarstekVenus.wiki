# Duravolt Plug-In Thuisbatterij - Verwendete Register

## 32104 - State of Charge (SOC)
**Funktion:** Read  
**Typ:** 2 u16  
**Einheit:** %  
**Skalierung:** 1%  

| Wert | Bedeutung |
|------|-----------|
| 0-100 | Ladezustand in Prozent |

---

## 41100 - Modbus Address (Slave ID)
**Funktion:** Write  
**Typ:** 2 u16  

| Wert | Bedeutung |
|------|-----------|
| 1-255 | Modbus Slave-Adresse setzen |

---

## 42000 - RS485 Control Mode
**Funktion:** Write  
**Typ:** 2 u16  

| Wert | Hex | Bedeutung |
|------|-----|-----------|
| 21930 | 0x55AA | RS485-Kontrolle aktivieren |
| 21947 | 0x55BB | RS485-Kontrolle deaktivieren |

---

## 42010 - Charge/Discharge Mode
**Funktion:** Write  
**Typ:** 2 u16  

| Wert | Bedeutung |
|------|-----------|
| 0 | Stop (alle Aktionen beenden) |
| 1 | Charge (Laden) |
| 2 | Discharge (Entladen) |

---

## 42020 - Charge Power
**Funktion:** Write  
**Typ:** 2 u16  
**Einheit:** W  
**Skalierung:** 1W  

| Wert | Bedeutung |
|------|-----------|
| 0 | Ladung gestoppt |
| 50-2500 | Ladeleistung in Watt |

---

## 42021 - Discharge Power
**Funktion:** Write  
**Typ:** 2 u16  
**Einheit:** W  
**Skalierung:** 1W  

| Wert | Bedeutung |
|------|-----------|
| 0 | Entladung gestoppt |
| 50-2500 | Entladeleistung in Watt |