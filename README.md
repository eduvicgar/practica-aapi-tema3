# Proyecto 13 - Señales de tráfico

Grupo A
- Wenjie Shan
- Eduardo Vicente García

## Descripción breve del reto y la solución

El objetivo en este proyecto consiste en estudiar la necesidad de emplear técnicas de deep learning
para poder reconocer señales de tráfico. Para ello, a partir del dataset GTSRB, se comprobará el rendimiento
de descriptores clásicos contra técnicas basadas en redes neuronales convolucionales y transformers para
determinar si el uso de estos descriptores (los cuales requieren de menos potencia de computación) son
suficientes para clasificar con precisión señales de tráfico. 

También, se ha propuesto como reto diseñar la señal más difícil de identificar. Con lo cual, se alterarán
algunas imágenes, reduciendo la luz, desenfocando, girando y añadiendo elementos que oculten parcialmente
la señal, con el fin de evaluar la robustez de los modelos.

Tras realizar el estudio, se ha observado que el descriptor HOG con kNN (FAISS) obtiene los mejores resultados (84,8 % en las 43 clases) y apenas se ve afectado por la falta de luz (82,6 % con un 10 % de luz), con lo cual se concluye que **sí es posible reconocer señales de tráfico sin usar deep learning**. Su punto débil es el desenfoque (36,2 %) y las pegatinas en el centro de la señal.

Respecto al reto, la señal más difícil de identificar que se ha podido diseñar es la siguiente:

![](señal_mas_dificil.png)

Se trata de una señal de paso de animales alterada con un desenfoque gaussiano (sigma = 3 px). Engaña a los cuatro descriptores con una sola alteración y es la que menos confianza deja en la clase real (0,02).

En cuanto a qué descriptor falla, cada uno falla ante una alteración distinta: HOG ante la pegatina en el centro (−44 puntos), ResNet-50 y CLIP ante el desenfoque (−43 y −33) y color + forma ante la poca luz (−22).

## Enlace para descargar el subconjunto usado

[Subconjunto GTSRB](https://upm365-my.sharepoint.com/:u:/g/personal/eduardo_vicente_alumnos_upm_es/IQD_pM8uPO_-S6KQgpz3Ru1kARdy6TCPrMAynKOelGQEXTM?download=1)

- Tamaño: ~61 MB (comprimido)

Dataset empleado: [GTSRB - German Traffic Sign Recognition Benchmark](https://www.kaggle.com/datasets/meowmeowmeowmeowmeow/gtsrb-german-traffic-sign)

Fuente de datos original: [benchmark.ini.rub.de](http://benchmark.ini.rub.de/)

> J. Stallkamp, M. Schlipsing, J. Salmen, and C. Igel. **The German Traffic Sign Recognition Benchmark: A multi-class classification competition.** In *Proceedings of the IEEE International Joint Conference on Neural Networks*, pages 1453–1460, 2011.


No se ha empleado la copia del dataset en torchvision (torchvision.datasets.GTSRB) porque el conjunto de entrenamiento tiene 26.640 imágenes, frente
a las 39.209 del conjunto de entrenamiento original. Al tener menos imágenes, hay clases con menos ejemplos, las cuales afectan a la realización del
subconjunto, ya que para hacer un subconjunto de entrenamiento de 7500 imágenes con una distribución uniforme, se requieren como mínimo 174 imágenes por clase,
mientras que la copia de torchvision tiene clases con 150 imágenes. Con lo cual, se ha empleado la copia del dataset GTSRB en Kaggle, que tiene la
partición completa y proviene de la fuente de datos original.

## Enlace de acceso al notebook en Colab

[Open in Colab](https://colab.research.google.com/drive/15tor95xvbRyC5bTCIdagDTZeXKV65zOM?usp=sharing)

## Tabla con los resultados principales

| Descriptor     | Normal     | Luz 10 %   | Borrosa    |
|----------------|-----------:|-----------:|-----------:|
| **HOG**        | **84,8 %** | **82,6 %** | **36,2 %** |
| CLIP ViT-B/32  | 67,3 %     | 24,9 %     | 9,8 %      |
| CNN ResNet-50  | 60,8 %     | 40,1 %     | 12,4 %     |
| Color + forma  | 16,2 %     | 6,6 %      | 10,1 %     |

## Instrucciones para reproducir los resultados

Basta con ejecutar el notebook completo y los resultados aparecerán. 

Cabe destacar que, por defecto, se incluyen los enlaces que descargan el subconjunto y los embeddings generados por 
ResNet-50 y CLIP ViT-B/32, de forma que se omiten celdas que requieren realizar muchos cálculos (cálculos de dhash, 
embeddings, etc...), ahorrando así tiempo de ejecución. En el caso de que se quieran calcular dichas celdas, 
solamente es necesario descomentar las líneas de código con las variables de los enlaces vacíos y comentar las líneas 
que contienen los enlaces.