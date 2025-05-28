# Metodología

<h3>1. Diseño de la solución</h3>
<p>El objetivo es enviar texto desde la Raspberry Pi a una pantalla OLED <strong>SSD1306 128×64 (I²C)</strong>.<br>

Para realizar la practica, el reto sigue el siguiente flujo:</p>
<pre><code>┌─────────┐   I²C   ┌────────────────┐
│Raspberry│────────▶│Pantalla SSD1306│
│   Pi    │         └────────────────┘
│(Python) │
└─────────┘
</code></pre>
<ol>
<li>
<p><strong>Inicializar el bus I²C.</strong></p>
</li>
<li>
<p><strong>Crear el objeto de la pantalla</strong> con la librería <code inline="">adafruit_ssd1306</code>.</p>
</li>
<li>
<p><strong>Limpiar la pantalla</strong> y preparar el canvas con Pillow (<code inline="">PIL</code>).</p>
</li>
<li>
<p><strong>Definir una función <code inline="">imprimeNombres()</code></strong> que recibe una cadena y la dibuja en el canvas.</p>
</li>
<li>
<p><strong>Mostrar dos veces</strong>:</p>
<ul>
<li>
<p>Los nombres predefinidos del equipo.</p>
</li>
<li>
<p>El texto que el usuario escribe por teclado (≤ 50 caracteres).</p>
</li>
</ul>
</li>
</ol>
<h3>2. Entradas y salidas</h3>

Tipo | Descripción | Restricciones
-- | -- | --
Entradas | 1) Cadena con los nombres del equipo.2) Cadena introducida por input() | Longitud recomendada ≤ 50 caracteres para que el texto quepa en la pantalla.
Salidas | Texto renderizado en el OLED 128×64 | Se borra la pantalla antes de cada nuevo mensaje.


<h3>3. Código explicado paso a paso</h3>

```python
from board import SCL, SDA
import busio
from PIL import Image, ImageDraw, ImageFont
import adafruit_ssd1306
import time
```

<p><em>Se importan los módulos necesarios: pines I²C, biblioteca Pillow para dibujar bitmap y el controlador SSD1306.</em></p>

```python
i2c = busio.I2C(SCL, SDA)                   # Inicia el bus I²C
disp = adafruit_ssd1306.SSD1306_I2C(128, 64, i2c)  # Crea el objeto pantalla
disp.fill(0); disp.show()                  # Limpia la pantalla

width, height = disp.width, disp.height    # Guarda dimensiones útiles
```

<h4>Función <code inline="">imprimeNombres()</code></h4>

```python
def imprimeNombres(nombre):
    image = Image.new('1', (width, height))        # Crea el objeto de nuestra imagen inicial
    draw = ImageDraw.Draw(image)
    font = ImageFont.load_default()                
     
    time.sleep(2)

    draw.rectangle((0, 0, width, height), fill=0)  # Borra el canvas
    draw.text((0, 0), nombre, font=font, fill=255) # Dibuja texto en la coordenada (0,0)

    disp.image(image)                              # Carga la imagen al display
    disp.show()                                    # Le hace refresh la pantalla, enseñando finalmente la imagen
```

<p><em>Notas</em></p>
<ul>
<li>
<p>El valor <code inline="">fill=255</code> activa los píxeles, el modo 1 significa 1 bit por píxel (blanco/negro).</p>
</li>
</ul>
<h4>Flujo principal</h4>

```python
names = "Armando Mac Beath\nMaria Jose Croche\nXimena Ortiz Gomez"
imprimeNombres(names)                      # Muestra primero los nombres del equipo

text = input("Ingresa texto: ")            # Espera al usuario
imprimeNombres(text)                       # Muestra el mensaje ingresado
```
</code></pre>
<h3>4. Condiciones de operación</h3>
<ul>
<li>
<p><strong>Hardware</strong>: Raspberry Pi (3 B+ o superior) y pantalla OLED SSD1306 alimentada a 3.3 V.</p>
</li>
<li>
<p><strong>Conexiones</strong>:</p>
<ul>
<li>
<p><code inline="">SCL</code> (GPIO 3) ↔ SCL de la pantalla.</p>
</li>
<li>
<p><code inline="">SDA</code> (GPIO 2) ↔ SDA de la pantalla.</p>
</li>
<li>
<p><code inline="">3V3</code> ↔ VCC y <code inline="">GND</code> ↔ GND.</p>
</li>
</ul>
</li>
</ul>

<h3>5. Validación de resultados</h3>
<ol>
<li>
<p>Al ejecutar el script, la pantalla debe mostrar primero los <strong>tres nombres</strong> durante unos segundos.</p>
</li>
<li>
<p>Después del prompt, el texto tecleado debe aparecer sin recortes ni distorsiones.</p>
</li>
<li>
<p>Para probar el límite de 50 caracteres, introducir una cadena larga y verificar que el mensaje completo o parcialmente visible corresponde al tamaño físico del display.</p>
</li>
</ol>
<hr>
