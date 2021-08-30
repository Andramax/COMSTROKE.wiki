------------------------------------------------------------
----------------------EJEMPLO-------------------------------
------------------------------------------------------------
# cc_id_cuenta#INT#P#6#ID DE LA CUENTA
# cc_codigo#VARCHAR(50)#N#7#CODIGO DE LA CUENTA
# cc_nombre#VARCHAR(50)#N#7#NOMBRE
# cc_descripcion#VARCHAR(250)#N#7#DESCRIPCION
# cc_fecha_creacion#DATETIME#N#2#FECHA DE CREACION
# cc_fecha_modificacion#DATETIME#N#2#FECHA DE MODIFICACION
------------------------------------------------------------
-----------------------Campos-------------------------------
------------------------------------------------------------
1*-Campo de la tabla
2*-Tipo de datos
3*-P,F,N(Primaria,Foranea,Normal)
4*-Bits
    0001=0x01  ->insertar
    0010=0x02  ->consultar
    0100=0x04  ->modificar
5*-Comentario

------------------------------------------------------------
-----------------------Linea de comando---------------------
------------------------------------------------------------
"bd_contabilidad" "I:\co_cuenta_contable.txt"   ejemplo

