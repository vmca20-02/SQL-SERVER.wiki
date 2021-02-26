                            ---EJERCISIOS VARIOS(Sotogarcia)---

### 1. ARTICULOS

USE dbTiendaInformatica

1.1. Obtener el precio medio de los productos de cada fabricante,mostrando el nombre del fabricante.

 . Sin INNER JOIN

 . INNER JOIN

--1.2.Obtener los nombres de los fabricantes que ofrezcan productos cuyo precio medio sea mayor o igual a 150.

Sin INNER JOIN

Con INNER JOIN

--1.3.Obtener el nombre y precio del artıculo mas barato

--1.4.Obtener una lista con el nombre y precio de los artıculos mas caros de cada proveedor(incluyendo el nombre del proveedor).

---Sin INNER JOIN--

---Con INNER JOIN---

---2.EMPLEADOS---

--USE dbEmpleadosDepartamentos

---2.1.Obtener el numero de empleados en cada departamento.

---2.2.Obtener los nombres y apellidos de los empleados que trabaja en departamentos cuyo presupuesto sea mayor de 60.000.

---Sin sub-consulta---

---Con sub-consulta---

---2.3.Obtener los datos de los departamentos cuyo presupuesto es superior al presupuesto medio de todos los departamentos.

---2.4.Obtener los nombres(unicamente los nombres) de los departamentos que tienen mas de dos empleados.

---Con sub-consulta---

---2.5.Reasignar a los empleados del departamento de investigacion(codigo 77) al departamento de informatica (codigo 14).

---2.6.Despedir a todos los empleados que trabajan para el departamento de informatica(codigo 14).

---2.7.Despedir a todos los empleados que trabajen para departamentos cuyo presupuesto sea superior a los 60.000



---3.LOS ALMACENES---

--USE dbAlmacenes

---3.1.Obtener los codigos de los almacenes en los cuales el valor medio de las cajas sea superior a 150.

---3.2.Obtener el numero de cajas que hay en cada almacen.

---No se tienen en cuenta los almacenes vacıos---

---Se tienen en cuenta los almacenes vacıos

---3.3.Obtener los codigos de los almacenes que estan saturados(los almacenes donde el numero de cajas es superior a la capacidad).

---3.4.Obtener los numeros de referencia de las cajas que estan en Bilbao.

---Sin sub-consultas---

---Con sub-consultas---

---3.5.Vaciar el contenido de los almacenes que estan saturados.



---4.PELICULAS Y SALAS---

--USE dbCinema

---4.1.Mostrar todas las pelıculas que no han sido caliﬁcadas.

---4.2.Mostrar todas las salas que no proyectan ninguna pelıcula.

--4.3.Mostrar la informacion de todas las salas y,si se proyecta alguna pelıcula en la
--    sala,mostrar tambien la informacion de la pelıcula.

--4.4.Mostrar la informacion de todas las pelıculas y,si se proyecta en alguna sala,
--    mostrar tambien la informacion de la sala.

--4.5.Mostrar los nombres de las pelıculas que no se proyectan en ninguna sala.

---CON JOIN---

---CON SUB-CONSULTA---

---4.6.Hacer constar que todas las pelıculas no caliﬁcadas han sido caliﬁcadas 'no reco-mendables para menores de 13 anios'.

---4.7.Eliminar todas las salas que proyectan pelıculas recomendadas para todos los publicos.

---CON SUB-CONSULTA---

---CON JOIN---

---5.LOS DIRECTORES---

--USE dbDespachos

---5.1.Mostrar los datos de los directores que no tienen jefes.

---5.2.Mostrar el numero de directores que hay en cada despacho.

---Sin tener en cuenta despachos vacios---

---Teniendo en cuenta despachos vacios---

---5.3.Mostrar los datos de los directores cuyos jefes no tienen jefes.

---5.4.Mostrar los nombres y apellidos de los directores junto con los de su jefe.

---Mostrar directores que no tienen jefes---

---Mostrar directores sin jefe---

---5.5.Mostrar el numero de despachos que estan sobreutilizados.

---5.6.Asignar a todos los empleados apellidados Perez un nuevo jefe con DNI 74568521.

---5.7.Despedir a todos los directores,excepto a los que no tienen jefe.



---6.PIEZAS Y PROVEEDORES---

--USE dbPiezasProveedores

---6.1.Obtener los nombres de los proveedores que suministran la pieza 1.

---SIN SUB-CONSULTA---

---CON SUB-CONSULTA---

--6.2.Obtener los nombres de las piezas suministradas por el proveedor cuyo codigo es HAL.

---SIN SUB-CONSULTA---

---CON SUB-CONSULTA IN---

---CON SUB-CONSULTA EXISTS---

---6.3.Obtener los nombres de los proveedores que suministran las piezas mas caras,
---    indicando el nombre de la pieza y el precio al que la suministran.

---7.LOS CIENTIFICOS---

--7.1.Sacar una relacion completa de los cientıﬁcos asignados a cada proyecto.Mostrar
--    DNI,Nombre del cientıﬁco,Identiﬁcador del proyecto y nombre del proyecto.

---SIN JOIN---

---CON JOIN---

--7.2.Obtener el numero de proyectos al que esta asignado cada cientıﬁco(mostrar el DNI y el nombre).

--7.3.Obtener el numero de cientıﬁcos asignados a cada proyecto(mostrar el identiﬁcador de proyecto y el nombre del proyecto).

---7.4.Obtener el numero de horas de dedicacion de cada cientiﬁco.

--7.5.Obtener el DNI y nombre de los cientıﬁcos que se dedican a mas de un proyecto y
--    cuya dedicacion media a cada proyecto sea superior a las 80 horas.

---CON SUB-CONSULTA---

---CON INNER JOIN---

---8.LOS GRANDES ALMACENES---

---8.1.Mostrar el numero de ventas de cada producto,ordenado de mas a menos ventas.

--8.2.Obtener un informe completo de ventas,indicando el nombre del cajero que realizo la venta,
--    nombre y precios de los productos vendidos,y piso en el que se encuentra la 
--    maquina registradora donde se realizo la venta.

---SIN JOIN---

---CON JOIN---

---8.3.Obtener las ventas totales realizadas en cada piso.

---8.4.Obtener el codigo y nombre de cada empleado junto con el importe total de sus ventas.

---8.5.Obtener el codigo y nombre de aquellos cajeros que hayan realizado ventas en pisos
---    cuyas ventas totales sean inferiores a los 500.

---9.LOS INVESTIGADORES---

---9.1.Obtener el DNI y nombre de aquellos investigadores que han realizado mas de una reserva.

---CON INNER JOIN---

---CON SUB-CONSULTA---

--9.2.Obtener un listado completo de reservas,incluyendo los siguientes datos:
  --1.DNI y nombre del investigador,junto con el nombre de su facultad.
  --2.Numero de serie y nombre del equipo reservado,junto con el nombre de la facultad a la que pertenece.
  --3.Fecha de comienzo y ﬁn de la reserva.

---9.3.Obtener el DNI y el nombre de los investigadores que han reservado equipos que no son de su facultad.

---CON INNER JOIN---

---CON EXISTS--

---9.4.Obtener los nombres de las facultades en las que ningun investigador ha realizado una reserva.

---9.5.Obtener los nombres de las facultades con investigadores 'ociosos'(investigadores que no han realizado ninguna reserva).

---CON SUB-CONSULTA(VERSION #1)---

---CON SUB-CONSULTA(VERSION #2)---

---9.6.Obtener el numero de serie y nombre de los equipos que nunca han sido reservados.

---CON INNER JOIN---

---CON SUB-CONSULTA IN---

---CON EXISTS---