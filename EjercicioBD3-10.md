# Bases de datos
### Consulta 11
Nos sirve realizar un `INNER JOIN` ya que solo queremos la instersección entre ambas tablas
```SQL
SELECT
    E.Nombre,
    E.Apellidos,
    D.Nombre AS NombreDepartamento,
    D.Presupuesto
FROM
    EMPLEADOS E
INNER JOIN
    DEPARTAMENTOS D ON E.Departamento = D.Codigo;
```

### Consulta 12
Nos sirve realizar un `INNER JOIN` ya que solo queremos la instersección entre ambas tablas y a diferencia de la anterior, ahora filtramos los resultados con la cláusula `WHERE`

```SQL
SELECT
    E.Nombre,
    E.Apellidos
FROM
    EMPLEADOS E
INNER JOIN
    DEPARTAMENTOS D ON E.Departamento = D.Codigo
WHERE
    D.Presupuesto > 60000;
```

### Consulta 13
`AVG`, es la forma de hacer promedios en SQL de una Columnas.
```SQL
SELECT
    *
FROM
    DEPARTAMENTOS
WHERE
    Presupuesto > (SELECT AVG(Presupuesto) FROM DEPARTAMENTOS);

```
### Consulta 14
Aca usamos having ya que es necesario haber filtrado aquellos departamentos que tienen más de dos empleados.
```SQl
SELECT
    D.Nombre
FROM
    DEPARTAMENTOS D
INNER JOIN
    EMPLEADOS E ON D.Codigo = E.Departamento
GROUP BY
    D.Codigo, D.Nombre 
HAVING
    COUNT(E.DNI) > 2;
```

### Consulta 15
Esta consulta cuenta con dos partes ya que se trata de insertardatos en una tabla
#### Añado el departamento
```SQL
INSERT INTO DEPARTAMENTOS (Codigo, Nombre, Presupuesto)
VALUES (11, 'Calidad', 40000);
```
#### Añado el empleado 
```SQL
INSERT INTO EMPLEADOS (DNI, Nombre, Apellidos, Departamento)
VALUES ('89267109', 'Esther', 'Vázquez', 11);
```

### Consulta 16
Para realizar 
```SQL
UPDATE DEPARTAMENTOS
SET Presupuesto = Presupuesto * 0.90; 
```

### Consulta 17
```SQL
UPDATE EMPLEADOS
SET Departamento = 14 
WHERE Departamento = 77; 
```

### Consulta 18
```SQL
UPDATE EMPLEADOS
SET Departamento = 14 
WHERE Departamento = 77; 
```

### Consulta 19
Es necesario que realicemos una `subconsulta` para poder verificar aquellos departamentos que tienen un presupuesto mayor a 60000
```SQL
DELETE FROM EMPLEADOS
WHERE Departamento IN (
    SELECT Codigo
    FROM DEPARTAMENTOS
    WHERE Presupuesto > 60000
);
```
### Consulta 20
NOOOOOO no hay que usar nunca un `DELETE` sin `WHERE` ??????
```SQL
DELETE FROM EMPLEADOS;
```


