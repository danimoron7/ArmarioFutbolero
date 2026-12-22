# Armario Futbolero

## Ficha de propuesta

| Apartado | Respuesta |
| --- | --- |
| Nombre de la aplicación | Armario Futbolero |
| Integrantes | Daniel Morón Márquez (proyecto individual) |
| ¿Qué hace? | Permite gestionar una colección de camisetas de fútbol. Se pueden marcar como compradas o deseadas y ver el total gastado. |
| Colección principal y sus campos | Camisetas: id, equipo, precio, talla y comprada |
| Qué se puede añadir, eliminar y modificar | Añadir y eliminar camisetas, y cambiar entre comprada y deseada |
| Valor calculado | Total gastado en las camisetas compradas |
| Filtro o buscador | Filtro por talla |
| Campos del formulario y qué se valida | Equipo (texto, obligatorio), precio (número, obligatorio y mayor que 0), talla (select, obligatorio) y comprada (checkbox) |
| Contexto 1 | Camisetas: guarda `camisetas` y ofrece `anadirCamiseta`, `eliminarCamiseta` y `cambiarComprada` |
| Contexto 2 | Tema: guarda `tema` (claro u oscuro) y ofrece `cambiarTema` |
| Componentes previstos | Header, Footer, BotonTema, Resumen, Filtro, ListaCamisetas, TarjetaCamiseta, FormularioCamiseta y MensajeError |
| Reparto inicial de tareas | Semana 1: estructura, datos, contextos y lista. Semana 2: formulario, filtro, resumen y README |
| Ampliaciones | Persistencia en localStorage y ordenar la lista por precio o equipo   |

## Boceto

![Boceto de la pantalla principal](./boceto.jpg)