# UTN-TUPaDProgramacion1
Trabajo Práctico.


#TRABAJO PRÁCTICO INTEGRADOR (REPETITIVAS - CONDICIONALES Y SECUENCIALES).

# EJERCICIO 1:"CAJA DEL KIOSCO"

while True:
    nombre = input(" Ingese su nombre: ")
    if nombre.isalpha():
         break
    else:  
         print("Error: sólo se permiten letras")

while True:
     productos = input("Ingrese la cantidad de productos a comprar: ")
     if productos.isdigit() and int(productos) > 0:
          productos = int(productos)
          break
     else:
          print("Error: ingrese un número entero positivo")
total_sin_descuento = 0
total_con_descuento = 0


for i in range(1,productos + 1):
    print(f"\nProducto {i}")

    while True:
      precio = input("Ingrese el precio: ")
      if precio.isdigit():
        precio = int(precio)
        break
      else:
        print("Error: ingrese un número valido")

    while True:
        descuento = input("¿Tiene descuento? (s/n): ").lower()
        if descuento == "s" or descuento == "n":
          break
        else:
          print("error: ingrese s o n ")
          
    total_sin_descuento += precio

    if descuento == "s":
        precio_final = precio * 0.9
    else:
       precio_final = precio

    total_con_descuento += precio_final

ahorro = total_sin_descuento - total_con_descuento
promedio = total_con_descuento / productos

print("\n---Resultado---")
print(f"cliente: {nombre}")
print(f"total sin descuento: $ {total_sin_descuento}")
print(f" total con descuento: $ {total_con_descuento:.2f}")
print(f" Ahorro total: $ {ahorro:.2f}")
print(f"Promedio por producto: $ {promedio:.2f}")

#EJERCICIO 2: "ACCESO AL CAMPUS Y LUGAR SEGURO"

print("#################################")

usuario_correcto = "alumno"
contraseña_correcta = "python123"

intentos = 0
acceso = False

while intentos < 3:
   print(f"\nintentos {intentos +1}/3")
   
   usuario = input("usuario: ")
   clave = input("clave: ")
   
   if usuario == usuario_correcto and clave == contraseña_correcta:
       print(" Acceso concedido.")
       acceso = True
       break
   else:
       print("Error:acceso denegado.")
       intentos += 1

if not acceso:
    print("Cuenta bloqueada")    
else:
    while True:
        print("\n1) estado 2) Cambiar clave 3) mensaje 4) Salir")
        opcion = input("opcion: ")

        if not opcion.isdigit():
          print("Error: ingrese un número válido.")
          continue

        opcion = int(opcion)

        if opcion < 1 or opcion > 4:
            print("Error: Opción fuera de rango.")
            continue

        if opcion == 1:
          print("Estado: inscripto")

        elif opcion == 2:
          nueva_clave = input("Nueva clave: ")
          confirmar = input("Confirmar clave: ")

          if len(nueva_clave) < 6:
            print("Error: Mínimo 6 caracteres")
          elif nueva_clave != confirmar:
            print(" Error: Las claves no coinciden")

          else:
            contraseña_correcta = nueva_clave
            print("Clave actualizada correctamente")

        elif opcion == 3:
          print(" Ingresar")

        elif opcion == 4:
          print("salir del sistema") 
          break
print("####################")

#EJERCICIO 3 ("AGENDA DE TURNOS CON NOMBRES")

# Turnos lunes
lunes1 = ""
lunes2 = ""
lunes3 = ""
lunes4 = ""

# Turnos martes
martes1 = ""
martes2 = ""
martes3 = ""

# 1. Nombre operador
operador = input("Ingrese su nombre: ")
while not operador.isalpha():
    operador = input("Error. Solo letras. Ingrese su nombre: ")

# 2. Menú
opcion = 0

while opcion != 5:
    print("\n1. Reservar turno")
    print("2. Cancelar turno")
    print("3. Ver agenda del día")
    print("4. Ver resumen")
    print("5. Salir")

    opcion = int(input("Opción: "))

    # 1. RESERVAR

    if opcion == 1:
        dia = int(input("1=Lunes, 2=Martes: "))

        nombre = input("Nombre del paciente: ")
        while not nombre.isalpha():
            nombre = input("Error. Por favor, ingrese solo letras: ")

        if dia == 1:
            # Verificar repetido
            if nombre == lunes1 or nombre == lunes2 or nombre == lunes3 or nombre == lunes4:
                print("Ya tiene turno ese día")
            else:
                if lunes1 == "":
                    lunes1 = nombre
                elif lunes2 == "":
                    lunes2 = nombre
                elif lunes3 == "":
                    lunes3 = nombre
                elif lunes4 == "":
                    lunes4 = nombre
                else:
                    print("No hay lugares disponibles")

        elif dia == 2:
            if nombre == martes1 or nombre == martes2 or nombre == martes3:
                print("Ya tiene turno ese día")
            else:
                if martes1 == "":
                    martes1 = nombre
                elif martes2 == "":
                    martes2 = nombre
                elif martes3 == "":
                    martes3 = nombre
                else:
                    print("No hay lugares disponibles")


    # 2. CANCELAR

    elif opcion == 2:
        dia = int(input("1=Lunes, 2=Martes: "))
        nombre = input("Nombre a cancelar: ")

        if dia == 1:
            if lunes1 == nombre:
                lunes1 = ""
            elif lunes2 == nombre:
                lunes2 = ""
            elif lunes3 == nombre:
                lunes3 = ""
            elif lunes4 == nombre:
                lunes4 = ""
            else:
                print("No encontrado")

        elif dia == 2:
            if martes1 == nombre:
                martes1 = ""
            elif martes2 == nombre:
                martes2 = ""
            elif martes3 == nombre:
                martes3 = ""
            else:
                print("No encontrado")

    # 3. VER AGENDA

    elif opcion == 3:
        dia = int(input("1=Lunes, 2=Martes: "))

        if dia == 1:
            print("Lunes:")
            print("1:", lunes1 if lunes1 != "" else "Libre")
            print("2:", lunes2 if lunes2 != "" else "Libre")
            print("3:", lunes3 if lunes3 != "" else "Libre")
            print("4:", lunes4 if lunes4 != "" else "Libre")

        elif dia == 2:
            print("Martes:")
            print("1:", martes1 if martes1 != "" else "Libre")
            print("2:", martes2 if martes2 != "" else "Libre")
            print("3:", martes3 if martes3 != "" else "Libre")


    # 4. RESUMEN

    elif opcion == 4:
        ocupados_lunes = 0
        ocupados_martes = 0

        if lunes1 != "": ocupados_lunes += 1
        if lunes2 != "": ocupados_lunes += 1
        if lunes3 != "": ocupados_lunes += 1
        if lunes4 != "": ocupados_lunes += 1

        if martes1 != "": ocupados_martes += 1
        if martes2 != "": ocupados_martes += 1
        if martes3 != "": ocupados_martes += 1

        print("Lunes ocupados:", ocupados_lunes, "libres:", 4 - ocupados_lunes)
        print("Martes ocupados:", ocupados_martes, "libres:", 3 - ocupados_martes)

        if ocupados_lunes > ocupados_martes:
            print("Más turnos: Lunes")
        elif ocupados_martes > ocupados_lunes:
            print("Más turnos: Martes")
        else:
            print("Empate")

print("Sistema cerrado")

print("#######################")

#EJERCICIO 4:
#ESCAPE ROOM: "LA BÓVEDA".

# Variables iniciales
energia = 100
tiempo = 12
cerraduras_abiertas = 0
alarma = False
codigo_parcial = ""

racha_forzar = 0  

# Bucle principal
while energia > 0 and tiempo > 0 and cerraduras_abiertas < 3:

    print("\n--- ESTADO ---")
    print("Energía:", energia)
    print("Tiempo:", tiempo)
    print("Cerraduras abiertas:", cerraduras_abiertas)
    print("Alarma:", alarma)

    print("\n1. Forzar cerradura")
    print("2. Hackear panel")
    print("3. Descansar")

    opcion = input("Elegí una opción: ")

    # Validación simple
    while opcion not in ["1", "2", "3"]:
        opcion = input("Error. Elegí 1, 2 o 3: ")

    # OPCIÓN 1: Forzar cerradura
    if opcion == "1":
        energia -= 20
        tiempo -= 2
        cerraduras_abiertas += 1
        racha_forzar += 1

        print("Forzaste una cerradura")

        if energia < 40:
            print("¡Riesgo de alarma!")
            activar = input("¿Activar alarma? (s/n): ")
            if activar.lower() == "s":
                alarma = True

        # regla anti-spam
        if racha_forzar == 3:
            alarma = True
            print("¡Activaste la alarma por forzar 3 veces seguidas!")

    # OPCIÓN 2: Hackear panel
    elif opcion == "2":
        energia -= 10
        tiempo -= 3
        racha_forzar = 0

        letra = input("Ingresá una letra: ")
        while not letra.isalpha() or len(letra) != 1:
            letra = input("Error. Ingresá solo UNA letra: ")

        codigo_parcial += letra.lower()

        if len(codigo_parcial) >= 8:
            cerraduras_abiertas += 1
            codigo_parcial = ""
            print("¡Abriste una cerradura hackeando!")

    # OPCIÓN 3: Descansar
    elif opcion == "3":
        energia += 15
        if energia > 100:
            energia = 100

        tiempo -= 1
        racha_forzar = 0

        if alarma:
            energia -= 10
            print("La alarma te quita energía extra")

    # BLOQUEO POR ALARMA
    if alarma and tiempo <= 3 and cerraduras_abiertas < 3:
        print("Sistema bloqueado por alarma")
        break

# RESULTADO FINAL
print("\n--- RESULTADO ---")

if cerraduras_abiertas == 3:
    print("¡VICTORIA! Abriste la bóveda")
elif energia <= 0 or tiempo <= 0:
    print("DERROTA: Te quedaste sin recursos")
else:
    print("DERROTA: Bloqueo por alarma")

print("#############")

#EJERCICIO 5: "ESCAPE ROOM (LA ARENA DEL GLADIADOR)"

print("---BIENVENIDOS A LA ARENA---")

# Variables iniciales
nombre = input("Nombre del gladiador: ")
while not nombre.isalpha():
    nombre = input("Error. Solo letras. Nombre: ")

vida_jugador = 100
vida_enemigo = 100
pociones = 3

ataque_pesado = 15
ataque_enemigo = 12

print(" ===INICIO DEL COMBATE===")

# Bucle principal
while vida_jugador > 0 and vida_enemigo > 0:

    print("\n--- ESTADO ---")
    print(nombre, "HP:", vida_jugador)
    print("Enemigo HP:", vida_enemigo)
    print("Pociones:", pociones)

    print("\n1. Ataque Pesado")
    print("2. Ráfaga Veloz")
    print("3. Curar")

    opcion = input("Elegí una opción: ")

    # Validación
    while not opcion.isdigit() or opcion not in ["1", "2", "3"]:
        opcion = input("Error. Elegí 1, 2 o 3: ")

    opcion = int(opcion)

    # OPCIÓN 1: Ataque pesado
    if opcion == 1:
        daño = ataque_pesado

        if vida_enemigo < 20:
            daño = daño * 1.5  # golpe crítico

        vida_enemigo -= int(daño)
        print(f"Atacaste al enemigo por {int(daño)} de daño")

    # OPCIÓN 2: Ráfaga veloz
    elif opcion == 2:
        print("¡Ráfaga de golpes!")

        for i in range(3):
            vida_enemigo -= 5
            print("Golpe conectado por 5 de daño")

    # OPCIÓN 3: Curar
    elif opcion == 3:
        if pociones > 0:
            vida_jugador += 30
            pociones -= 1
            print("Te curaste 30 puntos de vida")

            if vida_jugador > 100:
                vida_jugador = 100
        else:
            print("No quedan pociones")

    # Turno del enemigo (si sigue vivo)
    if vida_enemigo > 0:
        vida_jugador -= ataque_enemigo
        print(f"El enemigo te atacó por {ataque_enemigo} de daño")

# RESULTADO FINAL
print("\n--- RESULTADO ---")

if vida_jugador > 0:
    print(f"¡VICTORIA! {nombre} ganó la batalla")
else:
    print("DERROTA. Has caído en combate")

