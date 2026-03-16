# Proyecto_Integrador2
# Catálogo de Productos con Flet

## Descripción del proyecto

Este proyecto consiste en el desarrollo de una aplicación de catálogo de productos tecnológicos utilizando el framework **Flet** en Python.

La aplicación muestra diferentes artículos organizados en tarjetas visuales reutilizables. Cada tarjeta contiene la imagen del producto, su nombre, una descripción, el precio y botones de interacción.

El objetivo principal es aplicar conceptos de:

* reutilización de componentes
* diseño de interfaces gráficas
* programación orientada a objetos
* manejo de recursos locales

---

## Tecnologías utilizadas

* Python
* Flet
* Programación Orientada a Objetos

---
## Funcionalidades

* Visualización de productos en formato de tarjetas
* Botón para marcar productos como favoritos
* Botón para agregar productos
* Diseño adaptable mediante GridView
* Uso de componentes reutilizables
---
## Explicación del código

En esta sección se explica cómo está construido el código de la aplicación y cómo funcionan sus principales componentes.

---

### Importación de la librería

```python
import flet as ft
```

La primera línea del programa importa la librería **Flet**, la cual permite crear interfaces gráficas utilizando Python.

Se utiliza la abreviación `ft` para facilitar el acceso a los componentes del framework, como contenedores, botones, textos o imágenes.

---

### Definición de los datos de los productos

```python
productos = [
    {"n": "Laptop Pro", "d": "16GB RAM, 512GB SSD", "p": 1200, "i": "laptop.jpg"},
    {"n": "Mouse Gamer", "d": "Inalámbrico RGB", "p": 45, "i": "mouse.jpg"},
    {"n": "Teclado Mecánico", "d": "Switch Blue RGB", "p": 80, "i": "teclado.jpg"},
    {"n": "Monitor 4K", "d": "27 pulgadas IPS", "p": 350, "i": "monitor.jpg"},
    {"n": "Accesorios", "d": "Kit de limpieza", "p": 25, "i": "kit.jpg"},
    {"n": "Cargador", "d": "USB", "p": 30, "i": "cargador.jpg"},
]
```

Aquí se crea una lista llamada **productos** que contiene la información que se mostrará en el catálogo.

Cada elemento de la lista es un diccionario que representa un producto.
Los atributos utilizados son:

* **n** → nombre del producto
* **d** → descripción
* **p** → precio
* **i** → imagen del producto

Esta estructura permite recorrer fácilmente todos los productos para generar las tarjetas que se mostrarán en la interfaz.

---

### Creación de la clase ProductoCard

```python
class ProductoCard(ft.Container):
```

En esta parte se define una clase llamada **ProductoCard**.

Esta clase hereda de **Container**, un componente visual de Flet que permite agrupar y organizar otros elementos dentro de la interfaz.

El objetivo de esta clase es crear una **tarjeta reutilizable** que se utilizará para mostrar la información de cada producto.

---

### Constructor de la tarjeta

```python
def __init__(self, prod):
```

El constructor recibe como parámetro **prod**, que representa un producto de la lista de productos.

Dentro del constructor se configuran las propiedades visuales de la tarjeta.

```python
self.width = 250
self.padding = 15
self.bgcolor = ft.colors.WHITE
self.border_radius = 10
self.shadow = ft.BoxShadow(blur_radius=10, color=ft.colors.BLACK12)
```

Estas propiedades definen:

* el ancho de la tarjeta
* el espacio interno (padding)
* el color de fondo
* los bordes redondeados
* la sombra que mejora el aspecto visual

Esto ayuda a que las tarjetas tengan un diseño limpio y uniforme.

---

### Botón de favorito

```python
self.corazon = ft.IconButton(
    icon=ft.icons.FAVORITE_BORDER,
    icon_color=ft.colors.BLACK54,
    on_click=self.cambiar_corazon
)
```

Aquí se crea un botón de tipo icono que representa un **corazón**.

Inicialmente aparece como un corazón vacío.
Cuando el usuario hace clic en él, se ejecuta la función **cambiar_corazon**, la cual modifica el icono y su color.

Este botón se guarda en una variable llamada **corazon** para poder modificarlo posteriormente.

---

### Contenido de la tarjeta

```python
self.content = ft.Column([
```

Dentro del contenedor principal se utiliza un **Column**, que permite organizar los elementos de manera vertical.

Los elementos que forman parte de la tarjeta son:

**Imagen del producto**

```python
ft.Image(src=prod['i'], width=200, height=150, fit="contain")
```

Muestra la imagen del producto utilizando la ruta almacenada en el diccionario.

---

**Nombre del producto**

```python
ft.Text(prod['n'], weight="bold", size=18, color=ft.colors.BLACK)
```

Se muestra el nombre del producto en negritas y con un tamaño de letra mayor para destacarlo.

---

**Descripción del producto**

```python
ft.Text(prod['d'], size=12, color=ft.colors.BLACK87)
```

Se muestra una breve descripción con un tamaño de letra menor.

---

**Precio del producto**

```python
ft.Text(f"${prod['p']}", color=ft.colors.GREEN_700, weight="bold", size=16)
```

El precio aparece resaltado en color verde para que sea más visible para el usuario.

---

### Barra de acciones

```python
ft.Row([
    self.corazon,
    ft.ElevatedButton("Agregar", bgcolor=ft.colors.BLUE_GREY_900, color=ft.colors.WHITE)
], alignment="spaceBetween")
```

En esta sección se agregan los botones de acción dentro de una fila.

Los botones disponibles son:

* un botón de **favorito** representado por el corazón
* un botón **Agregar** que simula la acción de añadir el producto al carrito

---

### Función cambiar_corazon

```python
def cambiar_corazon(self, e):
```

Esta función se ejecuta cuando el usuario hace clic en el botón del corazón.

Si el icono actual es un corazón vacío, se cambia a un corazón lleno y se pinta de color rojo.

```python
if self.corazon.icon == ft.icons.FAVORITE_BORDER:
    self.corazon.icon = ft.icons.FAVORITE
    self.corazon.icon_color = ft.colors.RED
```

Si el usuario vuelve a hacer clic, el icono regresa a su estado original.

```python
else:
    self.corazon.icon = ft.icons.FAVORITE_BORDER
    self.corazon.icon_color = ft.colors.BLACK54
```

Finalmente se utiliza:

```python
self.update()
```

para actualizar la interfaz y reflejar el cambio.

---

### Función principal de la aplicación

```python
def main(page: ft.Page):
```

Esta función controla la página principal de la aplicación.

Se configuran algunas propiedades básicas:

```python
page.title = "Catálogo"
page.scroll = "auto"
page.bgcolor = ft.colors.YELLOW_50
```

Esto define:

* el título de la aplicación
* el desplazamiento automático
* el color de fondo

---

### Creación del catálogo con GridView

```python
grid = ft.GridView(expand=True, max_extent=300, child_aspect_ratio=0.7)
```

Se utiliza un **GridView** para mostrar los productos organizados en forma de cuadrícula.

Luego se recorren los productos para crear una tarjeta por cada uno.

```python
for p in productos:
    grid.controls.append(ProductoCard(p))
```

Cada producto del arreglo genera una instancia de la clase **ProductoCard**.

---

### Encabezado de la aplicación

```python
page.add(ft.Text("IconicShop", size=35, weight="bold", color=ft.colors.RED_800), grid)
```

Aquí se agrega el título de la tienda y debajo se muestra la cuadrícula de productos.

---

### Ejecución del programa

```python
if __name__ == "__main__":
    ft.app(target=main, assets_dir="assets")
```

Esta parte ejecuta la aplicación.

El parámetro **assets_dir="assets"** indica que las imágenes utilizadas por el programa se encuentran dentro de la carpeta llamada **assets**.

---
### Evidencias Visuales 
# Principal 
<img width="1257" height="718" alt="image" src="https://github.com/user-attachments/assets/64352301-f651-44b2-bf86-836fcdd82dba" />

# Tarjetas Productos
<img width="751" height="368" alt="image" src="https://github.com/user-attachments/assets/ea7fa9b3-e5d6-4ec9-bcac-d7f4d26b534f" />

# Boton Favorito
<img width="251" height="351" alt="image" src="https://github.com/user-attachments/assets/941cee04-9f70-4446-bbda-55bb9fd54076" />

### Codigo Completo 
```python
import flet as ft

productos = [
    {"n": "Laptop Pro", "d": "16GB RAM, 512GB SSD", "p": 1200, "i": "laptop.jpg"},
    {"n": "Mouse Gamer", "d": "Inalámbrico RGB", "p": 45, "i": "mouse.jpg"},
    {"n": "Teclado Mecánico", "d": "Switch Blue RGB", "p": 80, "i": "teclado.jpg"},
    {"n": "Monitor 4K", "d": "27 pulgadas IPS", "p": 350, "i": "monitor.jpg"},
    {"n": "Accesorios", "d": "Kit de limpieza", "p": 25, "i": "kit.jpg"},
    {"n": "Cargador", "d": "USB", "p": 30, "i": "cargador.jpg"},
]

class ProductoCard(ft.Container):
    def __init__(self, prod):
        super(ProductoCard, self).__init__()
        self.width = 250
        self.padding = 15
        self.bgcolor = ft.colors.WHITE
        self.border_radius = 10
        self.shadow = ft.BoxShadow(blur_radius=10, color=ft.colors.BLACK12)
        
        
        self.corazon = ft.IconButton(
            icon=ft.icons.FAVORITE_BORDER,
            icon_color=ft.colors.BLACK54, # Color inicial
            on_click=self.cambiar_corazon # Función que crearemos abajo
        )

        self.content = ft.Column([
            ft.Image(src=prod['i'], width=200, height=150, fit="contain"),
            
            
            ft.Text(prod['n'], weight="bold", size=18, color=ft.colors.BLACK),
            ft.Text(prod['d'], size=12, color=ft.colors.BLACK87),
            ft.Text(f"${prod['p']}", color=ft.colors.GREEN_700, weight="bold", size=16),
            
            ft.Row([
                self.corazon, 
                ft.ElevatedButton("Agregar", bgcolor=ft.colors.BLUE_GREY_900, color=ft.colors.WHITE)
            ], alignment="spaceBetween")
        ])

    
    def cambiar_corazon(self, e):
        if self.corazon.icon == ft.icons.FAVORITE_BORDER:
            self.corazon.icon = ft.icons.FAVORITE
            self.corazon.icon_color = ft.colors.RED
        else:
            self.corazon.icon = ft.icons.FAVORITE_BORDER
            self.corazon.icon_color = ft.colors.BLACK54
        
        self.update() 

def main(page: ft.Page):
    page.title = "Catálogo"
    page.scroll = "auto" 
    page.bgcolor = ft.colors.YELLOW_50
    
    grid = ft.GridView(expand=True, max_extent=300, child_aspect_ratio=0.7)
    for p in productos:
        grid.controls.append(ProductoCard(p))
    
    page.add(ft.Text("IconicShop", size=35, weight="bold", color=ft.colors.RED_800), grid)

if __name__ == "__main__":
    ft.app(target=main, assets_dir="assets")
```


