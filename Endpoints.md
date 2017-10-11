* **/location/search**

 Endpoint para obtener varios detalles de algun lugar en especifico, se reciben parametros JSON con el formato:

```
    {
      "location": {
        "address":
      }
    }
```

**Parametros**:

1. address puede ser tanto una direccion como "San Guillermo 294, Valparaiso" como un string que caracterice un lugar, ejemplo "Universidad Federico Santa Maria"

**Respuesta de ejemplo**:

![](https://i.imgur.com/0KgHxLk.png)

* **/location/recommendation**

  Endpoint para retornar una recomendacion, se reciben parametros JSON con el formato:

```
    {
      "data": {
        "address":
        "location":
        "type":
        "recommend":
      }
    }
 ```

**Parametros**:

1. address puede ser tanto una direccion como "San Guillermo 294, Valparaiso" como un string que caracterice un lugar, ejemplo "Universidad Federico Santa Maria"
1. location son las coordenadas (latitud y longitud) del lugar
1. type sirve para definir que tipos de lugares nos interesa, se acepta "point_of_interest", "university", etc, para ver mas tipos visitar [este link](https://developers.google.com/places/supported_types?hl=es-419)
1. recommend es el criterio de recomendacion y puede ser "rating" o "distance"

**Nota**: address y location son opcionales en el sentido de que si se omite address se debe poner location y vice versa, pero si o si uno de los dos debe de existir como parametro, en caso de poner ambos se le dara prioridad a address.

**Respuesta de ejemplo**:

![](https://i.imgur.com/undefined.png)