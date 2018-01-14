# Introducción 
    Esta es una práctica que permitirá crear publicaciones y buscar sobre los autores 
    y las publicaciones mismas. 

# Entities

![Publisher](https://github.com/asancgom/APAW-ECP2-EF-AngelaSanchez/blob/develop/ECP-publisher-author.png)

# API Rest

## Crear una publicación `POST /publisher {id, title, city, date}`
>Admite varias veces la misma publicación, pero no llamadas sin publicación o con la publicación vacía

Ejemplo:`POST /publisher {2, "Segunda publicación", "Madrid", "10/10/2017"}`

- Entrada:
   - Identificador, titulo, ciudad, fecha
- Respuesta:
   - `CREATED(201)`   
- Respuesta sin publicación: 
   - `BAD_REQUEST(400) {"error":"PublisherFieldInvalidException"}` 


## Obtener una publicación `GET /publisher/{id}`
Ejemplo:`GET /publisher/{2}`

- Entrada:
   - Identificador de la publicación
- Respuesta:
   - `OK (200) {"id":2,"title":"Segunda publicación", "city":"Madrid", "date": "10/10/2017"}`   
- Respuesta si id no existe, id no entero:
   - `BAD_REQUEST(400) {"error":"PublisherIdNotFoundException"} {"error":"RequestInvalidException"}` 

## Obtener la lista de publicaciones de un autor `GET /author/{id}/publisher`
Ejemplo:`GET /author/{1}/publisher`

- Entrada:
   - Identificador del autor
- Respuesta:
   - `OK (200)  {{"id":1,"title":"Primera publicación","city":"Zaragoza","date":"08/10/2010"},
{"id":2,"title":"Segunda publicación", "city":"Madrid", "date": "10/10/2017"}}`   
- Respuesta si id no existe, id no entero:
   - `BAD_REQUEST(400) {"error":"PublisherIdNotFoundException"} {"error":"RequestInvalidException"}` 

## Obtener la fecha de una publicación `GET /publisher/{id}/date`
Ejemplo:`GET /publisher/{2}/date`

- Entrada:
   - Identificador de la publicación
- Respuesta:
   - `OK (200)  {"date":"08/10/2010"}`   
- Respuesta si id no existe, id no entero:
   - `BAD_REQUEST(400) {"error":"PublisherIdNotFoundException"} {"error":"RequestInvalidException"}` 

## Obtener el número de publicaciones de un autor `GET /author/{id}/sum`
>Si no hay publicaciones devuelve NaN

Ejemplo:`GET /author/{1}/sum`

- Entrada:
   - Identificador del autor
- Respuesta:
   - `OK (200)  {2}`   
- Respuesta si id no existe, id no entero:
   - `BAD_REQUEST(400) {"error":"PublisherIdNotFoundException"} {"error":"RequestInvalidException"}` 


## Borrar una publicación `DELETE /publisher/{id}`
>Devuelve en el cuerpo la publicación borrada

Ejemplo:`DELETE /publisher/{2}`

- Entrada:
   - Identificador de la publicación
- Respuesta:
   - `OK(200) {"title":"Segunda publicación", "city":"Madrid", "date": "10/10/2017"}` 
