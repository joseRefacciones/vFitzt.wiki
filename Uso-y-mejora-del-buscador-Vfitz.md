## Propósito

Este documento está diseñado para cualquier persona dentro de Refacciones.com que desee mejorar, utilizar o entender el funcionamiento del buscador Vfitz en la plataforma.

## Conocimientos necesarios

Para comprender y aplicar la información aquí presentada, es necesario tener conocimientos técnicos básicos, especialmente relacionados con el formato de archivo JSON.

## Introducción al buscador Vfitz

Vfitz es una herramienta que permite filtrar por diferentes atributos de vehículos como:

Modelo

Año

Armadora

Submodelo

Motor (Engine)

Por defecto, Vfitz incluye algunas marcas populares como Ford, Volkswagen (VW), y Chrysler, entre otras. Estas marcas están disponibles al momento de agregar elementos desde la interfaz gráfica pero no se encuentran disponibles en ningún lugar para hacer el bulk edit con Excel, por tanto, tuve que realizar un paso extra para sacarlo de la base de datos de la herramienta!

No existe una ubicación específica en la plataforma para descargar el archivo JSON necesario para realizar ediciones masivas, ingresar nuevos vehículos o modificar los existentes. Por esta razón, se requiere un paso adicional para localizar y obtener este archivo.

Si modificas en bulk con excel, haz que cada campo de armadora o marca esté acorde a este archivo! Así no tenemos duplicación de marcas, como por ejemplo: FORD, Ford y ford; esta práctica conllevaría a que el usuario se confunda, sienta duda por nuestro sistema y no nos compre! 

## Recursos

### [Link al archivo JSON](https://github.com/joseRefacciones/vFitzt/blob/9e65b029872a3ad9301d792017daf2c3862cb623/makes.json)

### Formato JSON de ejemplo:
```
const makes = [
  {
    label: "ARO",
    value: "aro",
    custom: 0,
    id: null,
  },
  {
    label: "ARRA",
    value: "arra",
    custom: 0,
    id: null,
  }]

```

aún no sé para que sirven los valores de custom e id, lo descubiré cuando explore más la herramienta!