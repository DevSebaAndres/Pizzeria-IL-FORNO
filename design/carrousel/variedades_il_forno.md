# Catálogo de Variedades | IL FORNO Pizzería

Archivo de referencia para que el agente poble el carrusel interactivo de **"Nuestras Variedades"** siguiendo el layout oscuro con plato cenital destacado, tipografía de alto contraste y tarjeta lateral de detalle.

## Mapeo de Imágenes y Descripciones (Orden 1 al 5)

* **variedad-1-plato.jpg** ----> **"Napolitana"** + Masa artesanal al horno de barro con base de salsa de tomate, abundante muzzarella fundida, rodajas de tomate fresco, aceitunas verdes y un toque de orégano.

* **variedad-2-plato.jpg** ----> **"Muzzarella al Pesto"** + Clásica base de tomate y muzzarella derretida y gratinada, coronada con orégano aromático y copetes de pesto casero de albahaca.

* **variedad-3-plato.jpg** ----> **"Muzzarella Tradicional"** + La infaltable de la casa: masa crocante cubierta con abundante muzzarella, pinceladas de salsa de tomate condimentada, orégano y aceitunas verdes enteras.

* **variedad-4-plato.jpg** ----> **"Rúcula y Jamón Crudo"** + Base tibia de tomate y muzzarella fundida, terminada en frío con un colchón de rúcula fresca y finas fetas de jamón crudo estacionado.

* **variedad-5-plato.jpg** ----> **"Anchoas y Alcaparras"** + Sabor intenso de inspiración siciliana sobre base de tomate y muzzarella, con filetes de anchoas, alcaparras y orégano tostado al horno.

## Órdenes e Instrucciones para el Agente (UI / Desarrollo)

1. **Tratamiento de las imágenes (Recorte circular obligatorio):**
   * Las 5 imágenes (`variedad-1-plato.jpg` a `variedad-5-plato.jpg`) tienen formato horizontal 16:9 con fondo blanco puro y el plato centrado.
   * **Acción requerida:** Encerrar cada imagen en un contenedor cuadrado con `border-radius: 50%` y `overflow: hidden`, aplicando `object-fit: cover` y un ligero zoom (`scale`) para que el recorte coincida exactamente con el borde del plato blanco y elimine el fondo sobrante sobre el layout oscuro.
   * Aplicar una sombra proyectada suave (`drop-shadow`) al contenedor circular para darle profundidad sobre el fondo oscuro.

2. **Jerarquía del Título Principal (Hero del carrusel):**
   * Dividir el nombre de cada variedad en dos líneas con contraste tipográfico (Línea 1: `font-weight: 300` / Línea 2: `font-weight: 800`, en mayúsculas), replicando la referencia visual:
     * `PIZZA` / **NAPOLITANA**
     * `MUZZARELLA` / **AL PESTO**
     * `MUZZARELLA` / **TRADICIONAL**
     * `RÚCULA Y` / **JAMÓN CRUDO**
     * `ANCHOAS Y` / **ALCAPARRAS**

3. **Etiqueta Superior (Eyebrow):**
   * Mostrar un indicador dinámico sobre el título según el ítem activo: `#1 Más pedida`, `#2 Especial de la casa`, `#3 Clásica del horno`, `#4 Gourmet`, `#5 Sabor intenso`.

4. **Tarjeta Lateral Derecha (Overview / Ingredientes):**
   * Reemplazar la sección de chef/reseña de la referencia por el bloque de detalle de **IL FORNO**.
   * Inyectar la descripción de ingredientes correspondiente a la variedad activa.
   * Mantener las pestañas `Resumen` / `Ingredientes` o un bloque limpio con el detalle y un botón de acción directa (**"Pedir por WhatsApp"** enlazado al `3816362922` con mensaje precargado con el nombre de la variedad seleccionada).

5. **Navegación Inferior (Miniaturas del carrusel):**
   * Renderizar las 5 variedades en orden del 1 al 5 usando las mismas imágenes con recorte circular en tamaño miniatura (`thumb`) y el nombre corto debajo.
   * Al hacer clic en una miniatura o en las flechas laterales, actualizar con una transición suave (fade + leve rotación del plato) la imagen principal, el título, la etiqueta y la descripción.