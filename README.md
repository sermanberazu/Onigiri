# Onigiri

productos = ["ARROZ", "HARINA", "ACEITE", "AZUCAR","HARINA DE TRIGO"]
precios = [1.50, 1.20, 2.80, 1.40, 2.00]
cantidades = [20, 15, 10, 25, 30]

eliminados = []

continuar = True
while continuar:
    print("\n--- SISTEMA BASICO DE INVENTARIO... ---")
    print("1. Ver inventario")
    print("2. Agregar producto nuevo")
    print("3. Buscar y modificar producto")
    print("4. Vender producto (salida de mercancia)")
    print("5. Comprar producto (entrada de mercancia)")
    print("6. Calcular total en dolares del inventario")
    print("7. Eliminar producto")
    print("8. Salir")

    opcion = input("Seleccione una opcion (1-8): ").strip().upper()

    if opcion == "1":
        print("\n--- INVENTARIO ACTUAL ---")
        if len(productos) == 0:
            print("No hay productos registrados en el inventario.")
        else:
            for i, nombre in enumerate(productos, start=1):
                indice = i - 1
                print(f"{i}. {nombre} | Precio: ${precios[indice]:.2f} | Cantidad: {cantidades[indice]}")

    elif opcion == "2":
        nombre_nuevo = input("Ingrese el nombre del nuevo producto: ").strip().upper()
        if nombre_nuevo in productos:
            print("Ese producto ya existe en el inventario.")
        else:
            precio_nuevo = float(input("Ingrese el precio unitario en dolares: "))
            cantidad_nueva = int(input("Ingrese la cantidad inicial en existencia: "))
            if precio_nuevo > 0 and cantidad_nueva >= 0:
                productos.append(nombre_nuevo)
                precios.append(precio_nuevo)
                cantidades.append(cantidad_nueva)
                print("Producto agregado correctamente.")
            else:
                print("Datos invalidos. El precio debe ser mayor a 0 y la cantidad mayor o igual a 0.")

    elif opcion == "3":
        nombre_buscar = input("Ingrese el nombre del producto a buscar: ").strip().upper()
        if nombre_buscar in productos:
            indice = productos.index(nombre_buscar)
            print(f"\nProducto encontrado -> Nombre: {productos[indice]} | Precio: ${precios[indice]:.2f} | Cantidad: {cantidades[indice]}")
            print("¿Que dato desea modificar?")
            print("A. Nombre")
            print("B. Precio")
            print("C. Cantidad")
            dato = input("Elija una opcion (A, B o C): ").strip().upper()

            if dato == "A":
                nuevo_nombre = input("Ingrese el nuevo nombre: ").strip().upper()
                if nuevo_nombre in productos and productos.index(nuevo_nombre) != indice:
                    print("Ya existe otro producto con ese nombre.")
                else:
                    productos[indice] = nuevo_nombre
                    print("Nombre actualizado.")
            elif dato == "B":
                nuevo_precio = float(input("Ingrese el nuevo precio en dolares: "))
                if nuevo_precio > 0:
                    precios[indice] = nuevo_precio
                    print("Precio actualizado.")
                else:
                    print("El precio debe ser mayor a 0.")
            elif dato == "C":
                nueva_cantidad = int(input("Ingrese la nueva cantidad en existencia: "))
                if nueva_cantidad >= 0:
                    cantidades[indice] = nueva_cantidad
                    print("Cantidad actualizada.")
                else:
                    print("La cantidad debe ser mayor o igual a 0.")
            else:
                print("Opcion de modificacion no valida.")
        else:
            print("Producto no encontrado.")

    elif opcion == "4":
        nombre_venta = input("Ingrese el nombre del producto a vender: ").strip().upper()
        if nombre_venta in productos:
            indice = productos.index(nombre_venta)
            unidades_vender = int(input("Ingrese la cantidad de unidades a vender: "))
            if unidades_vender > 0 and unidades_vender <= cantidades[indice]:
                cantidades[indice] = cantidades[indice] - unidades_vender
                monto_venta = unidades_vender * precios[indice]
                print(f"Venta realizada. Monto total de la venta: ${monto_venta:.2f}")
            else:
                print("Cantidad invalida o superior a la existencia disponible.")
        else:
            print("Producto no encontrado.")

    elif opcion == "5":
        nombre_compra = input("Ingrese el nombre del producto a comprar: ").strip().upper()
        if nombre_compra in productos:
            indice = productos.index(nombre_compra)
            unidades_comprar = int(input("Ingrese la cantidad de unidades a ingresar: "))
            if unidades_comprar > 0:
                cantidades[indice] = cantidades[indice] + unidades_comprar
                print(f"Compra registrada. Nueva existencia de {productos[indice]}: {cantidades[indice]}")
            else:
                print("La cantidad a ingresar debe ser mayor a 0.")
        else:
            print("El producto no existe. Primero debe registrarlo como producto nuevo.")

    elif opcion == "6":
        total_inventario = 0.0
        for i in range(len(productos)):
            total_inventario = total_inventario + (precios[i] * cantidades[i])
        print(f"\nValor total del inventario disponible: ${total_inventario:.2f}")

    elif opcion == "7":
        nombre_eliminar = input("Ingrese el nombre del producto a eliminar: ").strip().upper()
        if nombre_eliminar in productos:
            indice = productos.index(nombre_eliminar)
            producto_borrado = productos.pop(indice)
            precios.pop(indice)
            cantidades.pop(indice)
            eliminados.append(producto_borrado)
            print(f"Producto '{producto_borrado}' eliminado del inventario.")
            print("Historial de productos eliminados:", eliminados)
        else:
            print("Producto no encontrado.")

    elif opcion == "8":
        print("Saliendo del sistema de inventario. ¡Hasta luego!")
        continuar = False

    else:
        print("Opcion invalida. Por favor elija un numero del 1 al 8.")
