# Trabajo Final Algoritmos y Est. de Datos - UTN.FRCU (2014)
##Consigna:
Implementar un programa que realice:
* Venta/Facturación.
* Actualización de stock.
* Lista de precios.
* Actualización de precios.
* Consulta de facturas.
* Consulta de artículos.
* Estadísticos de ventas.
* Pedido de artículos faltantes por proveedor.

###Tipos:
* Artículos: <br />
```pascal
    tArticulo = record
                    codigo:word;
                    descripcion:string[140];
                    proveedor:string[90];
                    stock:word;
                    stock_minimo:byte;
                    precio_venta:real;
                    precio_costo:real;
                end;
```
* Facturas:<br />
```pascal
    tFactura = record
                    nFactura:word;
                    fecha:tFecha;
                    nombre:string[50];
                    direccion:string[50];
					iva:real;
                    condicion_venta:1..2;		// 1: Contado; 2: Crédito
                    venta:tVenta;
                    total:real;
                end;
```

* Ventas: <br />
```pascal
    tVenta = array[1..15] of record
                                codigo:word;
                                cantidad:word;
                                descripcion:string[90];
                                precio_unitario:real;
                                precio_fila:real;
                            end;
```