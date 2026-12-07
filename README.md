# Fase-5-Fundamentos-de-programacion-
Respositorio para entrega de codigo de la fase 5

def calcular_pedido(stock_actual, stock_minimo):
    if stock_actual < stock_minimo:
        cantidad_pedir = stock_minimo - stock_actual
    else:
        cantidad_pedir = 0
    return cantidad_pedir


inventario = [
    ["ART01", "Teclado usb A", 8, 15],
    ["ART02", "Mouse Inalambrico", 20, 15],
    ["ART03", "Monitor 24 pulgadas", 4, 10],
    ["ART04", "Cable HDMI", 12, 12],
    ["ART05", "Memoria USB 32GB", 5, 25],
    ["ART06", "Diadema  con micrófono", 14, 10]
]
print("=== REPORTE DE REABASTECIMIENTO DE INVENTARIO ===")
print("")



for articulo in inventario:
    codigo = articulo[0]
    nombre = articulo[1]
    stock_actual = articulo[2]
    stock_minimo = articulo[3]
    
    pedido = calcular_pedido(stock_actual, stock_minimo)
    
    print("Artículo:", nombre, "- Cantidad a solicitar:", pedido)
