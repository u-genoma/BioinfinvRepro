# Predicción de complejos Proteina-Ligado

[Láminas de la clase.](Sesion 3.3 pred_proteinalig.pdf)

## Ejercicios de Predicción de afinidad y estructura del complejo GRB2-inhibidor

1) La proteína adaptadora GRB2 es una proteína multidominio involucrada en numerosas cascadas de señalización celular. Prediga utilizando [Boltz-2](http://build.nvidia.com/mit/boltz2) la estructura del complejo de GRB2-inhibidor (ácido (4-{(10R,11E,14S,18S)-18-(2-amino-2-oxoetil)-14-[(naftalen-1-il)metil]-8,17,20-trioxo-7,16,19-triazaspiro[5.14]icos-11-en-10-il}fenil)acético. Utilice el **código CCD: ZLY** para el inhibidor y la secuencia proteica de GRB2 disponible en Uniprot (código: P62993).

### Responda:

1. Copie una captura de imagen de la predicción.
2. Explique brevemente si la predicción del complejo proteína-inhibidor es confiable basándose en el test de distancias locales (plddt) y en la probabilidad de unión (affinity likelihood).
2) Prediga utilizando el servidor de Alphafold-3 (http://alphafoldserver.com/) solo la estructura de GRB2. Recuerde que el servidor tiene capacidad limitada para el modelado de algunos ligandos, por lo que no es posible modelar la estructura del inhibidor.

### Responda:

1. Copie una captura de imagen de la predicción de **Alphafold3**. 
2. Explique brevemente si los algoritmos de Alphafold3 y Boltz-2 predicen modelos confiables y similares para toda la estructura de la proteína. Fundamente su respuesta utilizando los parámetros plddt y PAE de Alphafold3 y plddt de Boltz-2.
3. Considerando la estructura y la calidad de la predicción del sitio de unión del inhibidor en GRB2 predicho por Boltz-2  y la confiablidad de la predicción de esa región en la estructura de GRB2 en Alphafold-3 ¿es ese sitio  una región estructuralmente confiable para la unión del inhibidor a GRB2?
