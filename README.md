# 🧩 Descripción general

Este documento explica cómo reemplazar el componente privado product-item-image dentro del archivo:

/snipplets/grid/item.tpl


El objetivo es permitir al desarrollador modificar y extender el comportamiento de la card del producto sin depender del componente privado, que no es editable ni sobrescribible dentro del entorno de Tiendanube.

:::warning Advertencia importante

El componente product-item-image es privado del sistema.
No puede modificarse directamente ni extenderse mediante includes, parámetros o templates.

Para personalizar su comportamiento, es necesario reemplazarlo completamente por un bloque de código propio, como se detalla en esta documentación.
:::

## 📍 Ubicación del reemplazo

Dentro de snipplets/grid/item.tpl, el componente privado aparece en este punto del código original:

:::


Ese bloque debe eliminarse o comentarse y ser reemplazado por nuestro bloque propio.

## 🔁 Bloque reemplazado (componente privado)
❌ Código original a eliminar
{{ component(
  'product-item-image',
  {
    image_lazy: true,
    image_lazy_js: true,
    image_thumbs: ['small', 'medium', 'large', 'huge', 'original'],
    image_data_expand: data_expand,
    image_secondary_data_sizes: 'auto',
    image_sizes: '(max-width: 768px)' ~ mobile_image_viewport_space ~ 'vw, (min-width: 769px)' ~ desktop_image_viewport_space ~ 'vw',
    secondary_image: show_secondary_image,
    slider: show_image_slider,
    slider_pagination: false,
    placeholder: true,
    custom_content: floating_elements,
    product_item_image_classes: { ... },
    control_next_svg_id: control_next_svg_id,
    control_prev_svg_id: control_prev_svg_id,
  }
) }}

## ✅ Bloque propio que lo reemplaza

El siguiente bloque reemplaza la totalidad de product-item-image replicando sus funcionalidades principales:

carga perezosa (lazyload)

imagen principal y secundaria

cálculo de aspect-ratio (padding-bottom)

atributos responsivos (srcset, sizes)

imágenes por variante

placeholders

labels/flags del producto

✔ Código final que debe colocarse en su lugar
:::

## 🧠 Funcionalidades del componente privado replicadas

El componente privado product-item-image incluía varias funciones internas:

control del container y clases predefinidas

placeholder + fade

imagen alternativa al hover

slider cuando había múltiples imágenes

gestión de tamaños srcset → responsive images

compatibilidad con quickshop

integración con labels flotantes

Nuestro bloque reproduce las funciones necesarias en el contexto de la grilla:

🔁 Funciones replicadas:

carga perezosa

cálculo automático del tamaño del contenedor (aspect-ratio)

imagen secundaria para hover

placeholders

manejo de variantes de color

integración con labels

estructura compatible con el resto del template

❌ Funciones NO replicadas (innecesarias en este contexto):

slider interno (swiper)

controles de navegación del slider

paginación del slider

Esto es intencional, ya que el slider del componente privado no era utilizado para este desarrollo.

## 🧱 Resumen del procedimiento de reemplazo
1. Abrir:
/snipplets/grid/item.tpl

2. Buscar:
{{ component('product-item-image', ...) }}

3. Eliminar o comentar el bloque completo.
4. Pegarlo por nuestro bloque custom (el que está en esta documentación).
:::tip Consejo

Si en el futuro se necesita extender aún más la card del producto, siempre se recomienda continuar sobre el bloque reemplazado, ya que el componente original no garantiza estabilidad ni compatibilidad en updates del tema.
:::
