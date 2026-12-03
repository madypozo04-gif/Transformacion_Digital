Codigo Python 
def calcular_promedio(numeros: list[float]) -> float:
    """ calcula el promedio aritmetico de una lista de numeros 
    Args: 
    numeros (list[float]): Lista de valores numericos (enteros o decimales)
    

    Returns:
        float: el promedio de los numeros ingresados. Retorna 0.0 si la lista esta vacia.
    """
    if not numeros:
        return 0.0
    return sum(numeros) / len(numeros)

#Ejmplo de uso 
notas= [8.5,9.0, 10.0, 7.5]
print(f"El promedio es: {calcular_promedio(notas)}")
'''[cite: 6]
Transformación Digital en Ciencia de Datos

Este repositorio contiene la actividad práctica correspondiente a la Unidad 1, enfocada en el uso de control de versiones con Git/GitHub y la aplicación de buenas prácticas de programación en Python.

Importancia de la Transformación Digital en la Ciencia de Datos

La Transformación Digital ha cambiado por completo la forma en que las organizaciones operan, pasando de procesos manuales a entornos totalmente interconectados que generan grandes volúmenes de información en tiempo real. Dentro de este contexto, la **Ciencia de Datos** cumple un rol fundamental por tres razones principales:

Toma de decisiones basada en evidencia:** Permite transformar los datos generados por plataformas digitales en conocimiento útil para optimizar procesos, reducir costos y anticipar tendencias.
Automatización e inteligencia:** Facilita la implementación de modelos predictivos y sistemas de Inteligencia Artificial que personalizan servicios y mejoran la eficiencia operativa.
Cultura de mejora continua:** Fomenta una mentalidad analítica dentro de los equipos, donde cada cambio o estrategia se evalúa con métricas reales y éticas.
Contenido del repositorio

README.md: Descripción general del proyecto y análisis sobre la Transformación Digital.
promedio.py: Script en Python que implementa una función modularizada y documentada mediante *docstrings* para calcular el promedio aritmético de una lista de números.
