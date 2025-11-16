# MÓDULO 7: Desarrollo de Aplicaciones Front-End con Framework VUE
María Teresa de la Fuente C.

## Ruta de repositorio: 
mt-dafonte/m7-abp3-tecnochile

# Actividad M7-ABP3_Almacenamiento de estado en Vuex

---

## Descripción
**Tecno Chile** es una tienda web de productos tecnológicos desarrollada con **Vue 3**, **Pinia** para el estado global y **Bootstrap 5** para el diseño responsivo.  
Permite a los usuarios:
- Ver productos destacados.
- Filtrar y buscar productos.
- Agregar productos al carrito.
- Iniciar sesión para ver información exclusiva como **código** y **stock** de cada producto.

---

## Tecnologías utilizadas
- **Vue 3**  
- **Pinia** (gestión de estado)  
- **Bootstrap 5** (diseño responsivo)  
- **JavaScript ES6+**  
- **HTML5 & CSS3**  

---

## Instalación

# Instalación

1. Clonar el repositorio y entrar al proyecto:

```
git clone <url-del-repositorio>
cd m7-abp3-tecnochile
```

2. Instalar dependencias
```
npm install
```

3. Ejecutar proyecto en modo desarrollo:
```
npm run dev
```

## Credenciales de prueba para login

Para probar la funcionalidad de usuario logueado:
```
Correo: correo@tecnochile.com

Contraseña: 123456
```
Al iniciar sesión con estas credenciales, se podrá ver el código y stock de cada producto en las tarjetas.

## Uso

Abrir el navegador en la URL que indique Vite (por defecto: http://localhost:5173/).

Navegar por los productos destacados o usar el buscador.

Iniciar sesión usando las credenciales de prueba para activar la información de usuario.

Agregar productos al carrito y gestionar cantidades desde el panel de carrito.

## Estructura del proyecto
```
/public
  /data
    products.json
/src
  /components
    NavBar.vue
    FeaturedProductsCard.vue
    Cart.vue
    ...
  /stores
    user.js
    products.js
    cart.js
  /services
    auth.js
  App.vue
  main.js
  ```

  ## Funcionalidades implementadas

- Login y logout de usuario.

- Visualización condicional de información (código y stock).

- Carrito de compras dinámico.

- Filtrado y visualización de productos 

- Uso de Bootstrap para diseño responsive.