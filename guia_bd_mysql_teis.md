# Xestión de Bases de Datos con MySQL

## Conexión co xestor de bases de datos dende terminal
É importante ser quen de acceder a unha base de datos (BD) por liña de comandos. Normalmente as BDs están instalandas en servidores Linux que non adoitan ter unha inteface gráfica e a maneira que temos de traballar con eles é mediante a liña de comandos, por exemplo, conectándonos de maneira remota ao servidor por medio do comando `ssh usuario@ip` do protocolo SSH (Secure SHell).

### Ubuntu
`mysql -u root -p`

Outros comandos:
```bash
# Comprobar que temos mysql instalado e ver a súa versión
mysql --version
# Comprobar que o servizo mysql está levantado
sudo systemctl status mysql

# Tamén podemos iniciar el serviczo (start), reinicialo (restart), detelo (stop) ou facer que se inicie só no arranque (enable)
# Exemplo
sudo systemctl restart mysql
```

### Windows
```bash 
# Imos ao cartafol onde está instalado mysql
cd 'C:\Program Files\MySQL\MySQL Server 8.0\bin'
# Executamos mysql
mysql -u root -p
```
### Truco Windows
Nestes pasos explícase como engadir o cartafol onde está o binario de MySQL ao PATH de Windows para que o atope directamente (igual que en Ubuntu), sen ter que ir ao directorio:

1. Abrir Variables de Entorno: Busca en el menú de inicio de Windows "Editar las variables de entorno del sistema" y ábrelo. También puedes hacer clic derecho en "Este equipo" > Propiedades > Configuración avanzada del sistema > Variables de entorno .

2. Localizar la variable Path: En la ventana que aparece, dentro de la sección "Variables del sistema" (o "Variables de usuario" si solo quieres que aplique a tu usuario), busca la variable llamada Path y haz clic en "Editar" .

3. Añadir la ruta:
    - Haz clic en "Nuevo" y pega la ruta exacta: C:\Program Files\MySQL\MySQL Server 8.0\bin 
    - Guardar y verificar: Acepta en todas las ventanas con "Aceptar". Es importante que cierres y vuelvas a abrir la ventana de CMD o PowerShell para que los cambios surtan efecto .


## Comandos para executar no inicio
Nos seguinte exemplos de código rodeamos entre símbolos < > a cadea de caracteres que terías que insertar ti (por exemplo, o nome dunha táboa ou dunha BD). Obviamente non tes que escribir ti os símbolos < >.

Unha vez que estamos dentro do sistema xestor de bases de datos (SXBD) os comandos que máis non interesan son os seguintes:

```bash
# Ver as base de datos que hai creadas
show databases;

# Eliminar unha base de datos
# Atención usar con coidado !!! Se inserimos datos nas táboas e usamos este comando perderemos as tábaos pero tamén os datos introducidos
drop database <nome_base_de_datos>;

# Crear unha base de datos nova
create database <nome_base_de_datos>;

# Comezar a usar unha base de datos (para crear/modificar tábaos, inserir datos ou facer consultas)
# Importante! Este é o primeiro paso antes de executar ningún comando, e debera ser das primeiras instruccións dun sript: dicirlle ao xestor, que BD imos usar de todas as que ten creadas
use <nome_base_de_datos>;
```

## Comandos básicos cando usamos unha BD concreta
```bash
# Seleccionar a BD coa que imos traballar
use <nome_base_de_datos>;

# Ver as taboas que ten creadas
show tables;

# Describir unha táboa concreta da BD, indicando campos, tipo de dato, se admite ou non NULL, se é unha clave primaria, se ten requisitos de unicidade ou se ten asignado algún valor por defecto
describe <nome_taboa>;

```

## Consellos traballando co MySQL Workbench
Abre a aplicación e en primeiro lugar conéctate ao servidor MySQL que tes instalado no teu ordenador. Deberías poder facelo co usuario e contrasinal root.

![Interfaz MySQL Workbench](images/workbench_gui.png)

- Deberías ver arriba unha conexión aberta (abonda con ter unha soa!)
- Os scripts cos que esteas traballando tenos sempre gardados nun cartafol da actividade/exame. 
- Organiza ben a información cunha estrutura de cartafoles. Por exemplo ten estas rutas: Bases-de-datos / UD-3 / Exercicios / 1-Liga-Baloncesto (é importante que a ruta, path en inglés, ao script SQL non teña ningún espazo, usa guións ou guións baixos en cambio)
- Ponlle aos scripts un nome significativo
- Ten os scripts colocados no editor cunha orde lóxica e segue sempre a mesma orde, serache máis fácil navegar entre eles e buscar un script concreto para executalo.

## Recomendacións de organizacións dos scripts para o exame
Recoméndovos ter creados e gardados os seguintes scripts e nesta orde, para evitar posibles problemas durante o exame.

1. **Script de creación da BD**. É o primeiro script que creas. Neste script tes os comandos necesarios para crear a base de datos con toda a súa estrutura. Non esperes a ter definida a BD ao completo para executala! Vai creando un bloque funcional (que compile) e executándoo pouco a pouco. Xa que é máis fácil depurar o código pouco a pouco que de golpe.

Por exemplo, co seguinte código mínimo xa podes executalo, e vas engadindo pouco a pouco novos campos, restricións e táboas. Así vas comprobando no panel inferior chamado Action output que todo está OK.
```sql
DROP DATABASE IF EXISTS bbdd_liga_baloncesto;
CREATE DATABASE IF NOT EXISTS bbdd_liga_baloncesto;

USE bbdd_liga_baloncesto;

DROP TABLE IF EXISTS equipos;

CREATE TABLE equipos (
    id_equipo       INT UNSIGNED NOT NULL AUTO_INCREMENT,
    nombre_equipo   VARCHAR(30) NOT NULL,
    PRIMARY KEY (id_equipo)
);
```

2. **Script para chequear a creación da BD**. Este segundo script ten como obxectivo validar que o que estamos programando en SQL está funcionando ben. Así comprobamos que está a base de datos creadas, que ten as tábaos que ten que ter e que os campos son os esperados. Se os executas deberás ver os resultados e un check verde na lista de comandos executados.

![Exemplo script check creación BD](images/worbench_check_creacion_bd.png)

3. **Opción a. Script para insertar datos manualmente coa interfaz gráfica (GUI, Graphic User Interface)**. Neste script seleccionamos a base de datos e facemos un select de todas as filas da táboa. Así abriranos un editor para inserir os datos. 

![Engadir tuplas manualmente ás táboas da BD](images/worbench_insert_manual.png)

⚠️ Se despois de engadir tuplas de datos executas o script de creación da BD é moi probable que elimines todos os datos inseridos, porque normalmente nese script poñemos un `DROP DATABASE` que elimina as táboas e os datos.

3. **Opción b. Script para insertar datos con comandos SQL**. Esta é outra alternativa que non debería fallarche. Deixo a continuación un exmplo de inserción de datos.

```sql
use bbdd_liga_baloncesto;

INSERT INTO jugadores
(dni, nombre_apellidos, fecha_nacimiento, nacionalidad, dorsal, id_equipo, fecha_fichaje)
VALUES
('11111111Z', 'Adrián López',  '2001-03-14', 'española',  14, 1, '2026-09-05'),
('22222222Z', 'Diego Martín',  '2000-07-22', 'española',  17, 1, '2026-09-06');
```

## Exportación dunha base de datos
É moi útil exportar unha BD coa súa estrutura de táboas e datos, por exemplo para crear backups ou trasladar a información dun servidor a outro.

Para exportar tes que ir ao menú Server > Data export.

Aquí tes unha explicación das opcións que habería que marcar.

![Exportar unha BD cos seus datos](images/worbench_export.png)

O ficheiro creado pola opción exportar é un ficheiro SQL normal, poderás ver nel a creación da BD, táboas, inserción de datos, etc. Só que ten algo máis de opcións de configuración que nós non introducimos.


![Ficheiro coa BD exportada](images/workbench_file_dump.png)

Este ficheiro podes executalo no mesmos servidor SQL ou noutro. Se o executas no mesmo servidor o lóxico é editar o inicio do script para crear a BD con outro nome, para non sobreescribila.





