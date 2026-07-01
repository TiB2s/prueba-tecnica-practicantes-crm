# Prueba Tecnica - Registro de Lead CRM

## Tiempo maximo

30 minutos.

## Contexto

En un CRM se registran leads o clientes interesados en productos. Cada registro debe guardar datos basicos del cliente, el producto de interes y el estado actual del lead para que el equipo comercial pueda hacer seguimiento.

## Objetivo

Construir una pantalla funcional para registrar un lead.

El postulante debe completar la plantilla inicial usando HTML, CSS y JavaScript puro, sin frameworks ni dependencias externas.

## Campos obligatorios

El formulario debe solicitar estos campos:

- Nombre del cliente
- DNI/RUC
- Telefono
- Producto interesado
- Estado del lead

## Validaciones esperadas

Se espera validar como minimo:

- Nombre del cliente: no debe estar vacio y debe tener al menos 3 caracteres.
- DNI/RUC: no debe estar vacio, debe contener solo numeros y debe tener 8 digitos para DNI o 11 digitos para RUC.
- Telefono: no debe estar vacio, debe contener solo numeros y debe tener al menos 9 digitos.
- Producto interesado: no debe estar vacio.
- Estado del lead: debe seleccionarse una opcion valida.

Si alguna validacion falla, se debe mostrar un mensaje claro indicando que dato falta o es incorrecto.

## Estados disponibles

El campo de estado debe permitir elegir una de estas opciones:

- Nuevo
- Contactado
- Interesado
- No interesado

## Comportamiento esperado

Al presionar el boton **Registrar**:

- Validar que los campos obligatorios esten completos.
- Mostrar un mensaje de error si falta algun dato.
- Si todo esta correcto, mostrar debajo un resumen del lead registrado.

## Extras opcionales

Si queda tiempo, se puede agregar:

- Mostrar una lista de leads registrados.
- Limpiar el formulario despues de registrar.
- Pintar el estado con color.
- Contar cuantos leads se registraron.

## Criterios de evaluacion

Se evaluara:

- Funcionalidad.
- Validaciones.
- Orden del codigo.
- Claridad visual.
- Explicacion final del postulante.

## Restricciones

- No usar frameworks.
- No usar dependencias externas.
- La prueba debe funcionar abriendo `index.html` en el navegador o usando Live Server.
