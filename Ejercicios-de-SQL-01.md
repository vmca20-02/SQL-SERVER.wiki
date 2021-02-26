# Ejercicios de Base de Datos Ana Cecilia Odio

1. Listar el número y nombre de cada proveedor

2. Si en la lista de selección se utiliza el *,este selecciona todos los campos de la tabla

3. Al agregar la cláusula Top n , listará los n primeros registros de la tabla seleccionada

4. Listar los números de  proveedor que aportan alguna pieza

5. Aplicar el distinct,para evitar obtener resultados duplicados

6. Listar el número de proveedor y de la pieza que aporta cada uno

7. Listar los números de proveedor y la cantidad que aportan de cada pieza

8. Obtener los nombres de proveedor y ciudad,para los proveedores de Paris con estado 10

9. Encontrar los números de proveedor y de pieza de las que se provee una cantidad mayor o igual a 100  pero menor o igual a 300

10. Obtener la información de todos los proveedor que tengan el apellido 'Salazar'

11. Obtener todos los nombres de Proveedor que tengan la sílaba 'al' dentro de su apellido.

12. Obtener todos los nombres de Pieza que finalicen con la letra 'o'.

13. Obtener todos los nombres de proveedor que habitan en una ciudad cuyo nombre tiene como tercera letra la 'n'.

14. Obtener la información de los proveedores en orden descendente de estado.

15. Obtener la información de las piezas en orden ascendente de peso.

16. Obtener la información de los proveedores en orden ascendente de ciudad.

### FUNCIONES INTEGRADAS

17. Listar cuantos proveedores viven en París.

18. Listar la cantidad de piezas rojas.

19. Obtener la cantidad de proveedores que aportan la pieza P2.

20. Obtener la cantidad total suministrada de la pieza P2.

21. Obtener el promedio de las cantidades de piezas que aportan los proveedores.

22. Obtener el mayor peso de una pieza.

23. Obtener la cantidad mínima de piezas que aporta un proveedor.

24. Listar la cantidad de proveedores que aportan piezas.

### AGRUPAMIENTO DE DATOS

25. Obtener el número de proveedor y la suma total de piezas que aporta.

26. Obtener la cantidad de piezas diferentes que aporta cada proveedor.

27. Una forma diferente para crearle una alias a una columna sin nombre.

### USO DEL HAVING

28. Listar la cantidad de piezas que aporta cada proveedor pero sin tomar en cuenta al proveedor S2.

29. Listar para cada proveedor la suma de todas las piezas suministradas,pero de manera que únicamente aparezcan los que aportan en total másde 500 piezas.

30. Listar para cada pieza, la cantidad total que de ella aportan entre todos los proveedores, pero, de manera que aparezcan 
únicamente las piezas de las que se aporta más de 600 piezas en total

30. VERSION OPCIONAL
Listar para cada pieza, la cantidad total que de ella aportan
--entre todos los proveedores, pero, de manera que aparezcan 
--únicamente las piezas con número mayor a P2 /PS(2)-->VER SI SE PUEDE OPTIMIZAR APROBADA

---CONSULTA DE MAS DE UNA TABLA---

--31,32,33  Listar el número, nombre de cada pieza suministrada, junto a
--          la cantidad  que se aporta de dicha pieza.

--34  Listar el número y nombre de cada pieza suministrada,
--    junto al número de proveedor que la suministra y a la
--    cantidad que aporta de dicha pieza.

--35 Obtener el nombre del proveedor , de la parte que suministra 
--   y la cantidad, para los proveedores que residen en Londres

--36 Listar para cada proveedor (por nombre),la cantidad de 
--   tipos de piezas que aporta, en orden de nombre del proveedor

--CANTIDAD DE PIEZAS QUE APORTA POR CADA TIPO 

--36(B) Obtener la información del proveedor y la pieza que están 
--      situados en la misma ciudad, pero que no aparezcan proveedores
--      cuyo estado sea 20.

--37.Obtener todas las posibles parejas de proveedor que residan en la misma ciudad

--38.Obtener los nombres de los proveedores que estén situados en la misma ciudad que el proveedor S1

--39 Obtener la información de los proveedores que tienen en null el atributo estado

--40 Obtener la información de los proveedores que no tienen null en el atributo estado

--41.Obtener los nombres de proveedores que suministran la pieza P2

--42.Esta es la consulta anterior pero sin necesidad de la subconsulta

--43. Obtener los nombres de proveedores que no suministran ninguna pieza

--44 Obtener los nombres de proveedores que no suministran la pieza P2

--45.Obtener los números de proveedor situados en la misma ciudad que el proveedor  S1

--46 Obtener los números de proveedor que posean el mayor estado

--47 Listar el número de pieza de la que menos unidades aporta un proveedor
                      
--48 Listar el número y nombre de la pieza de la que menos unidades aporta un proveedor(APROBAR)

--49 Obtener los nombres de los proveedores que suministren al menos una pieza roja

--50 Listar el número de proveedor que no aporta ni la pieza P4 ni la P5 

--51 Eliminar de la base de datos al proveedor que posea el estado menor
