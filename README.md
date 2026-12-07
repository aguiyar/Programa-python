# Nombre del estudiante: Juan Andres Aguilar Olaya
# Grupo: 213022_896
# Programa: Ingeniería de Sistemas
# Código Fuente: autoría propia
#
# Curso: Fundamentos de Programación (213022) - Fase 5 - Evaluación Final POA
# Problema 2: Promoción en el menú de un restaurante

# ---------------------------------------------------------
# DATOS INICIALES
# Matriz con formato: [Nombre del producto, Categoría, Precio base]
# ---------------------------------------------------------
menu = [
    ["Hamburguesa clásica", "Platos fuertes", 28000],
    ["Bandeja paisa",       "Platos fuertes", 35000],
    ["Sopa de verduras",    "Entradas",       12000],
    ["Nachos con queso",    "Entradas",       18000],
    ["Limonada de coco",    "Bebidas",         9000],
    ["Jugo de mora",        "Bebidas",         6500],
    ["Brownie con helado",  "Postres",        15000],
]

# Parámetros de la promoción
CATEGORIA_OBJETIVO = "Platos fuertes"   # categoría que recibe el descuento
UMBRAL_PRECIO = 30000                   # el precio base debe ser MAYOR a este valor
DESCUENTO = 0.15                        # 15 %


# ---------------------------------------------------------
# MÓDULO: calcula el precio final de un producto
# ---------------------------------------------------------
def calcular_precio_final(categoria, precio_base, categoria_objetivo, umbral):
    """Aplica 15 % de descuento si la categoría es la objetivo
    Y el precio base es mayor al umbral. Si no, deja el precio base."""
    if categoria == categoria_objetivo and precio_base > umbral:
        return precio_base * (1 - DESCUENTO)
    return precio_base


# ---------------------------------------------------------
# SALIDA: nombre, precio base y precio final
# ---------------------------------------------------------
def mostrar_informe(matriz):
    print("=" * 62)
    print("MENÚ CON PROMOCIÓN")
    print(f"Categoría objetivo: {CATEGORIA_OBJETIVO} | "
          f"Umbral: > ${UMBRAL_PRECIO:,.0f} | Descuento: {int(DESCUENTO * 100)} %")
    print("=" * 62)
    print(f"{'Producto':<24}{'Precio base':>14}{'Precio final':>16}")
    print("-" * 62)

    for fila in matriz:
        nombre = fila[0]
        categoria = fila[1]
        precio_base = fila[2]

        precio_final = calcular_precio_final(
            categoria, precio_base, CATEGORIA_OBJETIVO, UMBRAL_PRECIO
        )

        nota = "  (promo)" if precio_final < precio_base else ""
        print(f"{nombre:<24}{'$' + format(precio_base, ',.0f'):>14}"
              f"{'$' + format(precio_final, ',.0f'):>16}{nota}")

    print("=" * 62)


# ---------------------------------------------------------
# PROGRAMA PRINCIPAL
# ---------------------------------------------------------
mostrar_informe(menu)
