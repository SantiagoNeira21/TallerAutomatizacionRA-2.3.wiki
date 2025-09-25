# Informe de Práctica: Diseño de Diagrama Ladder y Validación en CODESYS & OPENPLC

## Introducción
En la industria moderna, la **automatización y el control de procesos** desempeñan un papel fundamental para garantizar eficiencia, seguridad y reducción de errores humanos.  
El presente informe documenta el diseño, implementación y validación de un sistema de control automático utilizando **CODESYS** y **OPENPLC**, orientado a la supervisión de niveles en un tanque químico mediante lógica combinacional.  

La práctica se desarrolló en tres fases:  
1. Diseño del **diagrama ladder** y simulación en CODESYS.  
2. Creación de una interfaz **HMI (Human-Machine Interface)** que representa sensores y actuadores.  
3. Validación del sistema en hardware real utilizando **OPENPLC** con un microcontrolador Arduino como PLC.  

Este documento recopila la lógica de diseño, la tabla de verdad, los diagramas, la configuración de variables y los resultados de las pruebas, en un formato de **Wiki** para su consulta académica y técnica.

---

## Objetivos

### Objetivo general
Diseñar, implementar y validar un sistema de control basado en lógica ladder para el monitoreo de niveles en un tanque, utilizando entornos de simulación (CODESYS) y hardware real (OPENPLC + Arduino).

### Objetivos específicos
- Analizar los requerimientos del sistema y traducirlos en una **tabla de verdad** que represente todos los posibles estados.  
- Diseñar un **diagrama ladder** en CODESYS que implemente la lógica definida.  
- Construir una **interfaz HMI** en CODESYS para visualizar el comportamiento del sistema con sensores e indicadores.  
- Configurar las **variables de entrada y salida** en OPENPLC para trasladar la lógica a un microcontrolador Arduino.  
- Probar el funcionamiento del sistema en simulación y en hardware, identificando limitaciones y proponiendo soluciones.  
- Documentar de manera detallada todo el proceso de diseño e implementación, en un formato que pueda ser consultado y reutilizado.  

---

## Tabla de verdad del sistema
El sistema trabaja con **3 entradas principales (sensores)**, un botón de arranque y variables auxiliares, que definen 4 salidas (más una de error no implementada en Arduino).  

### Entradas (Inputs)  
- `B1`: Sensor de nivel bajo  
- `B2`: Sensor de nivel correcto
- `B3`: Sensor de nivel alto  
- `Start`: Botón de inicio (booleano)  
- `Error`: Variable de error (booleano)  
- `Rele`: Relé de control (booleano)  

### Salidas (Outputs)  
- `H2`: Indicador de nivel bajo  
- `H1`: Indicador de nivel medio  
- `H3`: Indicador de nivel alto  
- `H4`: Indicador de nivel vacio 
- `H5`: Indicador de error (Para este caso, no usamos la salida H5 por una limiacion de salidas del arduino UNO, asi que para simular el error, el sistema se apaga).

### Lógica del sistema  
| B1 | B2 | B3 | Start | Error | H1 | H2 | H3 | H4 | Comportamiento esperado |
|----|----|----|-------|-------|----|----|----|----|-------------------------|
| 0  | 0  | 0  | 1     | 0     | 0  | 0  | 0  | 1  | Tanque vacío |
| 1  | 0  | 0  | 1     | 0     | 0  | 1  | 0  | 0  | Nivel bajo detectado |
| 1  | 1  | 0  | 1     | 0     | 1  | 0  | 0  | 0  | Nivel correcto |
| 1  | 1  | 1  | 1     | 0     | 0  | 0  | 1  | 0  | Nivel alto |
| *X*| *X*| *X*| 0     | 0     | 0  | 0  | 0  | 0  | Sistema apagado |
| *X*| *X*| *X*| *X*   | 1     | 0  | 0  | 0  | 0  | Sistema apagado por error|

---

## Desarrollo

### 1. Diseño en CODESYS
El proceso comenzó con la construcción de la tabla de verdad para identificar todas las condiciones del sistema.  
Con base en esta, se plantearon varias **iteraciones de diagramas ladder** hasta lograr un diseño funcional.  

El diagrama final incluye:  
- Lógica de arranque y apagado con la variable `Start`.  
- Condiciones de seguridad con la variable `Error`.  
- Encendido del (`H4`) vacio en función del nivel detectado.  
- Indicadores visuales (`H1`, `H2`, `H3`) según el estado de los sensores.  

**Diagrama Ladder en CODESYS:**  
![Diagrama Ladder CODESYS](https://github.com/SantiagoNeira21/TallerAutomatizacionRA-2.3/blob/d574eb4f7c2938fa3ef4174c0216266562f26650/images/image2.png?raw=true)

### 2. Visualización HMI en CODESYS
Se diseñó una interfaz HMI sencilla pero representativa:  
- Interruptores que simulan los sensores de nivel.  
- LEDs que indican los niveles y el estado del nivel.  
- Un botón de inicio que controla la activación del sistema.  

Esta HMI permitió validar de manera visual la lógica implementada en el ladder.  

**Visualización HMI en CODESYS:**  
![Diagrama Ladder CODESYS](https://github.com/SantiagoNeira21/TallerAutomatizacionRA-2.3/blob/d574eb4f7c2938fa3ef4174c0216266562f26650/images/image1.png?raw=true)

### 3. Validación en OPENPLC
Para llevar el proyecto al mundo real se utilizó **OPENPLC**, configurando un **Arduino** como PLC experimental.  

#### Configuración de variables  
Se declararon las entradas y salidas de acuerdo con las limitaciones del hardware. La salida `H5` (error) se omitió en el Arduino, reemplazándola por una lógica de reinicio con `Start`.  

**Asignación de variables en OPENPLC:**  
![Diagrama Ladder CODESYS](https://github.com/SantiagoNeira21/TallerAutomatizacionRA-2.3/blob/d574eb4f7c2938fa3ef4174c0216266562f26650/images/image3.png?raw=true)

#### Replicación del diagrama ladder  
Se migró el diagrama de CODESYS a la plataforma de OPENPLC. El resultado fue un esquema funcionalmente equivalente, preparado para su ejecución en el microcontrolador.  

**Diagrama Ladder en OPENPLC:**  
![Diagrama Ladder CODESYS](https://github.com/SantiagoNeira21/TallerAutomatizacionRA-2.3/blob/d574eb4f7c2938fa3ef4174c0216266562f26650/images/image4.png?raw=true)

---

## Conclusiones
- Se cumplió el objetivo principal de diseñar y validar un sistema de control automático basado en lógica ladder para un tanque.  
- La **tabla de verdad** fue clave para estructurar las condiciones lógicas y asegurar que cada combinación de entradas produjera la salida adecuada.  
- El uso de **CODESYS** permitió un diseño iterativo, depuración de errores y la construcción de una **HMI interactiva**.  
- La validación en **OPENPLC con Arduino** demostró la posibilidad de trasladar soluciones de software a hardware, adaptando las limitaciones (caso de la salida `H5`).  
- Se evidenció la importancia de un mecanismo de manejo de errores: al no disponer de `H5`, se implementó la condición de reinicio mediante la variable `Start`.  
- Este ejercicio refuerza la utilidad de la programación en **Ladder Diagram (LD)** como estándar en la automatización industrial y su aplicación en entornos de aprendizaje.  

---

## Referencias
- Documentación de **OPENPLC**: [https://www.openplcproject.com](https://www.openplcproject.com)  
- Material guía de la práctica (RA2.3.pdf).  
