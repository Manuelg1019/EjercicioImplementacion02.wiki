Welcome to the EjercicioImplementacion02 wiki!


# diagrama de clases y glosario de terminos

[enlace de diagrama de clases en genmymodel] (https://app.genmymodel.com/api/projects/_jM3wYAIrEe6JlLbgf0QSMg/diagrams/_jM3wYwIrEe6JlLbgf0QSMg/svg)

Plataforma: En este contexto, son las distintas plataformas de streaming existentes.

Canal: Se refiere al espacio dentro de una plataforma de streaming donde se emiten contenidos en directo o pregrabados. Puede estar asociado a un streamer concreto y tener identidad propia.

Streamer: Persona responsable de la transmisión de contenidos en directo a través de un canal de streaming. Puede tener un apodo o seudónimo, una descripción personal y una presencia en las redes sociales.

Categoría: son etiquetas o clasificaciones utilizadas para organizar y facilitar la búsqueda de contenidos. En este caso, se utilizan para identificar actividades, espacios y temas que ocurren durante las retransmisiones.

Actividades: se etiquetan como "actividades", es decir, denotan actividades o eventos que ocurren durante la retransmisión, como juegos, debates, entrevistas, etc.

Espacios: se refiere a los lugares físicos donde tiene lugar la retransmisión en directo, como estudios de grabación o espacios al aire libre.

Temas: se refiere a temas o asuntos específicos que se tratan durante la emisión, como música, política, tecnología, etc.

Imagen: representación visual, normalmente en forma de archivo gráfico, utilizada para identificar visualmente una categoría específica.


RELACIONES 

la clase principal es Canal

la relación entre canal y plataforma => agregación                                                   
la relación entre canal y streamer => composición                                        
la relación entre canal y stream => agregación                                     
la relación entre canal y categoría => agregación                                      
la relación entre streamer y stream => composición                                    
