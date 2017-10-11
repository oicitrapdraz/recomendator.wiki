* **/location/search**

 Endpoint para obtener varios detalles de algun lugar en especifico, se reciben parametros JSON con el formato:

        {
          "location": {
            "address":
          }
        }

  - address puede ser tanto una direccion como "San Guillermo 294, Valparaiso" como un string que caracterice un lugar, ejemplo "Universidad Federico Santa Maria"

* **/location/recommendation**

  Endpoint para retornar una recomendacion, se reciben parametros JSON con el formato:

    {
      "data": {
        "address": direccion,
        "type": tipo de punto de interes,
        "recommend": criterio de recomendacion
      }
    }

  - address puede ser tanto una direccion como "San Guillermo 294, Valparaiso" como un string que caracterice un lugar, ejemplo "Universidad Federico Santa Maria"
  - type sirve para definir que tipos de lugares nos interesa, se acepta "point_of_interest", "university", etc, para ver màs tipos visitar [este link](https://developers.google.com/places/supported_types?hl=es-419)
  - recommend es el criterio de recomendacion y puede ser "rating" o "distance"