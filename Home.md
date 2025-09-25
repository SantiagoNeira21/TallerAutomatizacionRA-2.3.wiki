# Informe de Práctica: Diseño de Diagrama Ladder y Validación en CODESYS & OPENPLC

## Introducción
El presente informe tiene como objetivo documentar el diseño, implementación y validación de un sistema de control automático utilizando **CODESYS** y **OPENPLC**, orientado a la supervisión de niveles en un tanque químico mediante lógica combinacional.  
El trabajo se centra en la creación de un **diagrama ladder**, la simulación de un **HMI (Human-Machine Interface)** y la posterior validación en hardware real mediante **Arduino**.

---

## Objetivos
- Diseñar un diagrama ladder funcional para el control y monitoreo de niveles de un tanque químico.  
- Implementar una interfaz HMI en **CODESYS** para simular sensores, interruptores y salidas.  
- Validar el sistema en **OPENPLC** con hardware real (Arduino).  
- Documentar el proceso de diseño, pruebas y resultados en formato **Wiki**.  

---

## Tabla de verdad del sistema
El sistema trabaja con **3 entradas (sensores)** y **4 salidas**.  
- **Entradas (Inputs):**  
  - `B1`: Sensor de nivel bajo  
  - `B2`: Sensor de nivel medio  
  - `B3`: Sensor de nivel alto  
  - `Start`: Botón de inicio (booleano)  
  - `Error`: Variable de error (booleano)  
  - `Rele`: Relé de control (booleano)  

- **Salidas (Outputs):**  
  - `H1`: Indicador de nivel bajo  
  - `H2`: Indicador de nivel medio  
  - `H3`: Indicador de nivel alto  
  - `H4`: Bomba/Salida de control  
  - `H5`: Error (no disponible en Arduino, se simula apagando el sistema con `Start`)  

| B1 | B2 | B3 | Start | Error | H1 | H2 | H3 | H4 | Comportamiento esperado |
|----|----|----|-------|-------|----|----|----|----|-------------------------|
| 0  | 0  | 0  | 1     | 0     | 0  | 0  | 0  | 1  | Tanque vacío, bomba encendida |
| 1  | 0  | 0  | 1     | 0     | 1  | 0  | 0  | 1  | Nivel bajo detectado |
| 1  | 1  | 0  | 1     | 0     | 1  | 1  | 0  | 0  | Nivel medio, bomba apagada |
| 1  | 1  | 1  | 1     | 0     | 1  | 1  | 1  | 0  | Nivel alto, bomba apagada |
| *X*| *X*| *X*| 0     | 0     | 0  | 0  | 0  | 0  | Sistema apagado manualmente |
| *X*| *X*| *X*| 1     | 1     | 0  | 0  | 0  | 0  | Error → Sistema detenido |

---

## Desarrollo

### 1. Diseño en CODESYS
Se realizó la implementación del diagrama ladder de manera iterativa. Tras varios intentos, se obtuvo un diseño funcional que cumplió con los requisitos del control del tanque.  

**Diagrama Ladder en CODESYS:**  
![Diagrama Ladder CODESYS](imagen1)  

**Visualización HMI en CODESYS:**  
Se construyó una interfaz con interruptores (simulando sensores) y LEDs (simulando indicadores).  
![Visualización HMI](imagen2)  

---

### 2. Validación en OPENPLC
Para llevar la solución a hardware real se utilizó **OPENPLC**, configurando un Arduino como PLC de prueba.  

1. Se definieron las variables de entrada/salida:  
   - Inputs: `B1`, `B2`, `B3`, `Start`, `Error`, `Rele`.  
   - Outputs: `H1`, `H2`, `H3`, `H4`.  
   - La salida `H5` no fue implementada por limitaciones del Arduino.  

**Asignación de variables en OPENPLC:**  
![Variables en OPENPLC](imagen3)  

2. Se replicó el diagrama ladder en la herramienta de programación de OPENPLC.  

**Diagrama Ladder en OPENPLC:**  
![Diagrama Ladder en OPENPLC](imagen4)  

---

## Conclusiones
- Se logró diseñar un sistema de control funcional para el monitoreo de niveles de un tanque químico, validado tanto en simulación (CODESYS) como en hardware (OPENPLC + Arduino).  
- La tabla de verdad permitió definir la lógica del sistema antes de la implementación.  
- El uso de CODESYS facilitó la creación de una HMI interactiva que simula sensores e indicadores.  
- La validación en OPENPLC demostró la compatibilidad de la solución con hardware real, aunque con la limitación de no contar con la salida `H5`.  
- En caso de error, se definió un mecanismo alternativo: apagar el sistema y requerir reinicio mediante la variable `Start`.  

---

## Referencias
- Documentación oficial de **CODESYS**: [https://www.codesys.com](https://www.codesys.com)  
- Documentación de **OPENPLC**: [https://www.openplcproject.com](https://www.openplcproject.com)  
- Material guía de la práctica (RA2.3.pdf).  
