### 🛍️ Mini Tienda Online con Streamlit + FakeStoreAPI
--- 
Este proyecto es una aplicación web de e-commerce simple, desarrollada en Python + Streamlit, que consume datos desde FakeStoreAPI

Permite a los usuarios:

- Iniciar sesión con credenciales de prueba.
- Navegar productos con filtros dinámicos y búsqueda en vivo.
- Agregar productos al carrito de compras.
- Calcular el total del carrito.
- Redirigirse a un pago externo (ejemplo con PayPal sandbox).
- Visualización moderna con logo, sidebar y catálogo de productos con imágenes.


**🚀 Tecnologías usadas**

- **Python 3.10**
- **Streamlit:** Framework para la app web.
- **Requests:** Consumo de la API FakeStore.
- **Patrones de diseño:** Strategy para ordenamiento, separación en módulos.
- **FakeStoreAPI:** Datos de productos, usuarios y categorías.

**📂 Estructura del proyecto**

📦 tienda-online

```
├── app.py                 # Punto de entrada principal de la aplicación
├── core
│   ├── api.py             # Cliente para consumir FakeStoreAPI
│   ├── auth.py            # Manejo de login (usuarios FakeStoreAPI)
│   ├── cart.py            # Clase para manejar el carrito
│   ├── sort.py            # Estrategia de ordenamiento (patrón Strategy)
│
├── ui
│   ├── layout.py          # Configuración inicial de la app (logo, tema, página)
│   ├── login.py           # Formulario de inicio de sesión
│   ├── sidebar.py         # Sidebar con filtros, carrito y botón de pago
│   ├── catalog.py         # Renderizado de productos en formato grid
│
├── requirements.txt       # Dependencias del proyecto
└── README.md              # Documentación del proyecto
```

**⚙️ Instalación y ejecución**

1. Clonar el repositorio

```
git clone https://github.com/tuusuario/tienda.git
cd tienda-online
```

2. Crear entorno virtual e instalar dependencias
```
python -m venv .venv
source venv/bin/activate   # Linux/Mac
.venv\Scripts\activate      # Windows

pip install -r requirements.txt
```

3. Ejecutar la aplicación
```
streamlit run app.py
```
**👤 Usuarios de prueba**

Puedes iniciar sesión con cualquiera de los usuarios de FakeStoreAPI:


| Username   | Password  |
| ---------- | --------- |
| johnd      | m38rmF$   |
| mor_2314   | 83r5^_    |
| kevinryan  | kev02937! |
| donero     | 9x1Z9Xh$  |
| daviderick | 3r5@1fd!  |

**🛠️ Funcionalidades principales**

**🔑 Login**
- Inicio de sesión contra /users de FakeStoreAPI.
- Valida usuario y contraseña.

**🛍️ Catálogo de productos**

* Muestra productos con:
    * Imagen
    * Título
    * Precio
    * Descripción
    * Botón Agregar al carrito

**🎯 Filtros y búsqueda**
* Filtro por categoría.
* Búsqueda en vivo por texto.
* Ordenamiento por precio (menor-mayor / mayor-menor).

**🛒 Carrito**
* Muestra productos seleccionados.
* Calcula total dinámicamente.
* Botón “Pagar ahora” → redirige a PayPal sandbox (ejemplo).

**💳 Pago**
* Botón que abre un link externo:
```
payment_url = "https://www.sandbox.paypal.com/signin"
```