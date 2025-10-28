# PRUEBA
#Bucles ejemplo 1
"""
Los bucles (Loops) son una estructura que permitie ejecutar un bloque de código varias veces

while -> Mientras se cumpla una condición
for -> repetir un código un número específico de veces. Se pueden usar en listas, tuplas, cadenas y diccionarios

"""

#ejemplo for -> En este caso repetiremos un bloque de código 5 veces
def p1() -> None:
    for j in range(1,6): #si no se define, el rango empieza en 0. El número final no se llega a tocar.
        print("Iteración número:", j) #i es el número de iteración
    return()
#p1()

#ejemplo for -> En este caso lo utilizaremos en una lista
def p2():
    frutas = ["manzana", "banana", "pera","naranja"] #definimos una lista de frutas
    contador=0
    for i in range(len(frutas)):
        print(i) #se repite el código por cada objeto de la lista.
        print(frutas[i])
    return()
#p2()

#ejemplo while -> Un contador como el p1
def p3() -> None:
    i = 1
    while i <= 5: #Se ejecutará mientras se cumpla esta condición 
        print("Contador:", i)
        i = i + 1 # es lo mismo que i = i + 1
    return()
#p3()

#ejemplo for -> utilizaremos sentencias de control de bucle break, continue y else
def p4() -> None:
    for i in range(10):
        if i == 2:
            continue #Termina la iteración, pero sigue el bucle.
        if i == 5:
            break #Termina por completo el bucle.

        print(i)
    else: # Se ejecuta al acabar el bucle si no ha ocurrido break
        print("Bucle completado")  # No se ejecuta porque hubo un break
    return() 
p4()
