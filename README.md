<picture>
<source media="(prefers-color-scheme: dark)" srcset="imagenes/portada_oscuro.svg">
<img src="imagenes/portada_claro.svg" width="100%" alt="Joel Reyes García. Matemáticas Algorítmicas e IA. Algorithmic Mathematics and AI. ESFM, IPN, México">
</picture>

Entreno redes neuronales en simulación, mido qué aprendieron de verdad y las llevo al mundo real.

*I train neural networks in simulation, measure what they actually learned, and bring them to real hardware.*

**[jowlab.com](https://jowlab.com)**: mi CV interactivo, con todos los proyectos · *my interactive CV, with every project*

## [Learning Robot Arm](https://github.com/Jowl0/learning-robot-arm)

<a href="https://github.com/Jowl0/learning-robot-arm"><img src="imagenes/portada_brazo.jpg" width="100%" alt="learning-robot-arm, Joel Reyes García. El brazo simulado lleva el cubo a la meta"></a>

Un brazo que **ve** con una red convolucional, **decide** con una red entrenada por imitación y **corrige** milímetros con lo que aprendió de sus propios intentos. En progreso.

*It **sees** with a convolutional network, **decides** with a network trained by imitation, and **corrects** by millimeters using what it learned from its own attempts. Work in progress.*

<table>
<tr>
<td width="50%"><img src="imagenes/simulacion.webp" width="100%" alt="En simulación, la red toma el cubo y lo deja en la meta"></td>
<td width="50%"><img src="imagenes/brazo_real.webp" width="100%" alt="El brazo real toma el cubo, visto desde su cámara"></td>
</tr>
<tr>
<td align="center">Simulación · <em>Simulation</em></td>
<td align="center">Brazo real · <em>Real arm</em></td>
</tr>
</table>

<picture>
<source media="(prefers-color-scheme: dark)" srcset="imagenes/brazo_oscuro.svg">
<img src="imagenes/brazo_claro.svg" width="100%" alt="En simulación: 300 de 300 cubos en su lugar, 83 % al primer intento y 1.7 mm de error. Con reglas a mano: 299, 66 % y 3.1 mm">
</picture>

Medido en simulación, en 300 casos no usados al entrenar, contra reglas escritas a mano. Las redes se entrenan en PyTorch con más de un millón de decisiones generadas en un simulador propio, y corren en Rust con inferencia escrita desde cero. Al probar cada parte por separado, la mejora vino de las correcciones aprendidas, no de imitar más.

*Measured in simulation on 300 held-out cases, against hand-written rules. The networks are trained in PyTorch on over a million decisions generated in a custom simulator, and run in Rust with inference written from scratch. Testing each part separately showed that the gain comes from the learned corrections, not from more imitation.*

[Simulación en vivo · *Live simulation*](https://brazo-robot.jowlab.com/) | [Código y resultados · *Code and results*](https://github.com/Jowl0/learning-robot-arm)

## [Fuzzy C-means](https://github.com/Jowl0/fuzzy-c-means)

Agrupar flores con un algoritmo que avisa cuando duda. Acierta lo mismo que K-means, 134 de 150, pero sus 16 errores están entre las 43 flores en las que duda. En equipo con Rodrigo Sosa Mendoza.

*Grouping flowers with an algorithm that says when it is unsure. It is as accurate as K-means, 134 of 150, but all 16 mistakes are among the 43 flowers it doubts. Teamwork with Rodrigo Sosa Mendoza.*

<a href="https://github.com/Jowl0/fuzzy-c-means"><img src="imagenes/fuzzy.png" width="100%" alt="Cada flor según la certeza del algoritmo: los 16 errores están entre las 43 con certeza menor a 0.8"></a>

## [Cantor Set](https://github.com/Jowl0/cantor-set)

Un fractal calculado en Rust y explorado en Python. Lo interesante fue medirlo: Rust calcula rápido, pero pasar los datos a Python se come casi toda la ventaja.

*A fractal computed in Rust and explored in Python. Measuring it was the interesting part: Rust computes fast, but handing the data to Python eats most of the advantage.*

<picture>
<source media="(prefers-color-scheme: dark)" srcset="imagenes/cantor_oscuro.svg">
<img src="imagenes/cantor_claro.svg" width="100%" alt="4 194 304 intervalos: Python puro 1037 ms, Rust desde Python 653 ms, solo el cálculo en Rust 102 ms">
</picture>

## Tools

| Área · *Area* | Herramientas · *Tools* |
|---|---|
| **IA** · *AI* | PyTorch, scikit-learn, NumPy, pandas, OpenCV |
| **Simulación** · *Simulation* | Rust, Python, MuJoCo |
| **Sistema y escritura** · *Systems and writing* | Linux (NixOS), Git, LaTeX |
| **Por gusto** · *For fun* | ESP32 (C++), electrónica e impresión 3D · *electronics and 3D printing* |

## Contact

[reyesgarciajoel3@gmail.com](mailto:reyesgarciajoel3@gmail.com)
