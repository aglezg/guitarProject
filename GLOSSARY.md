# Cancionero de guitarra

Web para aprender canciones con la guitarra, donde los usuarios publican letras con acordes y las valoran entre ellos.

## Language

### Canciones

**Canción**:
La letra con Acordes que publica un Creador, con su título y su Autor. Dos Usuarios que publican la misma obra crean dos Canciones distintas.
_Avoid_: Versión, tema, cifrado

**Etiqueta**:
Lo que identifica a las Canciones que corresponden a la misma obra, porque coinciden en título y Autor aunque estén escritos con distintas mayúsculas, tildes, signos o espacios.
_Avoid_: Obra, grupo

**Autor**:
El compositor o artista de una Canción, tenga o no cuenta en la web.
_Avoid_: Creador, usuario

**Acorde**:
Conjunto de notas que se tocan a la vez, escrito en cifrado americano (A, Bm, G/B) sobre la parte de la letra donde suena.
_Avoid_: Nota

**Tono**:
La referencia musical en la que está una Canción, expresada como un Acorde (por ejemplo, D).
_Avoid_: Tonalidad

**Cambio de tono**:
Desplazar todos los Acordes de una Canción la misma distancia, para que suene más aguda o más grave.
_Avoid_: Transposición

### Personas

**Usuario**:
Una persona con cuenta en la web.

**Nombre de usuario**:
El identificador único y público de un Usuario, que se muestra precedido de "@" (por ejemplo, @ana) para no confundirlo con un Autor.
_Avoid_: Alias, nick

**Creador**:
El Usuario que ha publicado una Canción.
_Avoid_: Autor

**Administrador**:
El Usuario que puede borrar cualquier Canción o Comentario.

### Valoración

**Puntuación**:
La nota de 0 a 5 estrellas, con un decimal, que un Usuario da a una Canción de otro. Cada Usuario tiene como mucho una por Canción.
_Avoid_: Ranking, voto

**Comentario**:
Texto que un Usuario deja en una Canción.
_Avoid_: Respuesta, opinión

**Me gusta**:
El apoyo de un Usuario a un Comentario.
_Avoid_: Voto, puntuación
