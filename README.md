# ============================================================
#  FUNDAMENTOS DE PROGRAMACION - 213022
#  Fase 5 - Evaluacion Final POA
#  Problema 3: Auditoria de Inventario
# ============================================================

# --- Colores ANSI ---
RESET  = "\033[0m"
BOLD   = "\033[1m"
CYAN   = "\033[96m"
GREEN  = "\033[92m"
YELLOW = "\033[93m"
RED    = "\033[91m"
WHITE  = "\033[97m"

# --- Funcion para determinar cantidad a pedir ---
def calcular_pedido(stock_actual, stock_minimo):
    if stock_actual < stock_minimo:
        cantidad = stock_minimo - stock_actual
    else:
        cantidad = 0
    return cantidad

# --- Matriz de inventario ---
# Formato: [Codigo, Nombre, Stock Actual, Stock Minimo Requerido]
inventario = [
    ["ART001", "Papel Bond A4",       30,  50],
    ["ART002", "Toner Impresora",      8,   5],
    ["ART003", "Lapiceros Azules",    12,  20],
    ["ART004", "Archivadores",         2,  10],
    ["ART005", "Resaltadores",        15,  15],
]

# --- Encabezado ---
print()
print(CYAN + "█" * 58 + RESET)
print(CYAN + "█" + WHITE + BOLD + "     SISTEMA DE AUDITORIA DE INVENTARIO                 " + CYAN + "█" + RESET)
print(CYAN + "█" + "  Fundamentos de Programacion - Fase 5 Evaluacion POA   " + CYAN + "█" + RESET)
print(CYAN + "█" * 58 + RESET)
print()

# --- Encabezado de la tabla ---
print(WHITE + BOLD + f"{'CODIGO':<10} {'NOMBRE':<22} {'ACTUAL':>8} {'MINIMO':>8} {'A PEDIR':>9}" + RESET)
print("-" * 58)

# --- Recorrer la matriz y mostrar resultados ---
i = 0
while i < len(inventario):
    codigo       = inventario[i][0]
    nombre       = inventario[i][1]
    stock_actual = inventario[i][2]
    stock_minimo = inventario[i][3]
# --- Pie ---
print()
print(CYAN +  "█" * 58 + RESET)
print(CYAN + "█" + WHITE + "             Revise los articulos en ROJO.              " + CYAN + "█" + RESET)
print(CYAN +  "█" * 58 + RESET)
print()
