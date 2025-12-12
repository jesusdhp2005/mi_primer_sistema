🟢 Básico: Cálculo de Propiedades Geométricas con 'math'
Viendo
Este ejemplo fundamental demuestra cómo importar el módulo 'math' para acceder a constantes matemáticas como pi y funciones como 'sqrt' (raíz cuadrada) y 'pow' (potencia), aplicando estos conceptos al cálculo del área y la hipotenusa de un triángulo.

import math

radio = 5
lado1 = 3
lado2 = 4

# Calcular el área de un círculo
area_circulo = math.pi * math.pow(radio, 2)
print(f"Área del círculo con radio {radio}: {area_circulo:.2f}")

# Calcular la hipotenusa de un triángulo rectángulo
hipotenusa = math.sqrt(math.pow(lado1, 2) + math.pow(lado2, 2))
print(f"Hipotenusa del triángulo con lados {lado1} y {lado2}: {hipotenusa:.2f}")
Análisis: El código importa el módulo 'math' al inicio, permitiendo el uso de sus funciones y constantes. 'math.pi' proporciona el valor de Pi. 'math.pow(base, exponente)' calcula la potencia, mientras que 'math.sqrt(numero)' calcula la raíz cuadrada. Estos se combinan para calcular el área de un círculo y la hipotenusa de un triángulo rectángulo, mostrando el uso directo de las capacidades de la librería.


--------------------------------------------------------------------------------


🔵 Intermedio: Simulación de Lanzamientos de Moneda con 'random' y Bucles
Este ejemplo intermedio utiliza el módulo 'random' para simular 1000 lanzamientos de moneda. Almacena los resultados en una lista y luego itera sobre ella para contar la frecuencia de caras y cruces.

import random

lanzamientos = []
num_lanzamientos = 1000

# Simular lanzamientos y guardar resultados en una lista
for _ in range(num_lanzamientos):
    resultado = random.choice(['Cara', 'Cruz'])
    lanzamientos.append(resultado)

# Contar caras y cruces
conteo_caras = 0
conteo_cruces = 0
for resultado in lanzamientos:
    if resultado == 'Cara':
        conteo_caras += 1
    else:
        conteo_cruces += 1

print(f"Total de lanzamientos: {num_lanzamientos}")
print(f"Caras: {conteo_caras}")
print(f"Cruces: {conteo_cruces}")


--------------------------------------------------------------------------------


🟣 Avanzado: Filtrado y Agregación de Datos con 'statistics'
Este algoritmo avanzado muestra cómo importar funciones específicas de la librería 'statistics' para analizar un conjunto de datos numéricos. Calcula la media y la mediana de una lista de puntuaciones, y filtra las puntuaciones que superan un umbral definido.

from statistics import mean, median

puntuaciones = [75, 88, 92, 65, 78, 95, 80, 70, 90, 85, 98, 60, 82, 77, 89]
umbral_aprobacion = 80

# Calcular media y mediana
media_puntuaciones = mean(puntuaciones)
mediana_puntuaciones = median(puntuaciones)

# Filtrar puntuaciones por encima del umbral usando un bucle
puntuaciones_altas = []
for p in puntuaciones:
    if p >= umbral_aprobacion:
        puntuaciones_altas.append(p)

print(f"Puntuaciones originales: {puntuaciones}")
print(f"Media de las puntuaciones: {media_puntuaciones:.2f}")
print(f"Mediana de las puntuaciones: {mediana_puntuaciones:.2f}")
print(f"Puntuaciones iguales o superiores a {umbral_aprobacion}: {puntuaciones_altas}")
print(f"Número de puntuaciones altas: {len(puntuaciones_altas)}")



--------------------------------------------------------------------------------



🚀 Desafío de Síntesis (4to Algoritmo)
Crea un programa que simule las lecturas de sensores de temperatura (números enteros entre -5 y 35) para una serie de 20 puntos de datos. Utiliza el módulo 'random' para generar estos datos. Luego, el programa debe: 1. Calcular e imprimir la temperatura promedio. 2. Identificar e imprimir la temperatura máxima y mínima. 3. Contar e imprimir cuántos puntos de datos están por encima de los 30 grados. 4. Contar e imprimir cuántos puntos de datos están por debajo de los 0 grados.

💡 Usa `import random` y `random.randint(a, b)` para generar las 20 temperaturas.
💡 Almacena las temperaturas generadas en una lista para facilitar su procesamiento.
💡 Para el promedio, puedes usar las funciones `sum()` y `len()` de la lista.
💡 Para encontrar la temperatura máxima y mínima, las funciones `max()` y `min()` son muy útiles.
💡 Utiliza un bucle `for` para iterar sobre la lista de temperaturas y una estructura condicional `if` para aplicar los criterios de conteo (mayor de 30, menor de 0).