## Pantalla OLED
### Diseño de la solución propuesta
**Objetivo:** Mostrar diferentes mensajes en una pantalla OLED de 128x64.

* **Entradas:**
    * Mensaje dado por el usuario desde el teclado.
    * Nombre de los integrantes desde el script.

* **Salidas:**
    * Mensajes en la pantalla OLED.

* **Condiciones de operación:**
   * El programa se ejecuta una vez, mostrando los nombres de los integrantes y esperando un mensaje del usuario. 

**Estrategia de diseño:** 
  * Conexión física entre la Raspberry Pi y la pantalla OLED utilizando los pines I2C (SDA y SCL). 
 * Configuración del bus I2C.



## Código
### 1. Instalación de librerías
`pip3 install adafruit-circuitpython-ssd1306`

`sudo apt-get install python3-pil`

---
### 2. 