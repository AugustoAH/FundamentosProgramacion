# Fundamentos de Programación en Python

Material de clase para aprender Python desde cero: apuntes, ejemplos, ejercicios, talleres y pequeños proyectos. Está pensado para estudiantes que empiezan a programar y para quien quiera repasar las bases.

## Cómo empezar

Necesitas Python 3 y un editor; en clase usamos Visual Studio Code.

```bash
git clone https://github.com/AugustoAH/FundamentosProgramacion.git
cd FundamentosProgramacion
python3 -m venv .venv
source .venv/bin/activate        # En Windows: .venv\Scripts\activate
pip install -r requirements.txt
python "3.Temas/1_Condicional.py"
```

Las librerías de `requirements.txt` solo hacen falta para los módulos de archivos, Excel y análisis de datos.

## Ruta de aprendizaje

Sigue este orden: lee el apunte, ejecuta el ejemplo y resuelve el ejercicio.

| # | Tema | Apunte | Ejemplo | Ejercicio |
| --- | --- | --- | --- | --- |
| 1 | Tipos de datos y operadores | [Tipos](2.Informacion/TiposDatosyEstructura.txt) · [Operadores](2.Informacion/OperandosOperadores.txt) | | [Practicar](4.Ejercicios/EjercicioOperadores.py) |
| 2 | Cadenas de texto | [Leer](2.Informacion/CadenaCaracteres.txt) | | [Practicar](4.Ejercicios/EjercicioIterarCadena.py) |
| 3 | Condicionales | [Leer](2.Informacion/EstructuraCondicional.txt) | [Ver](3.Temas/1_Condicional.py) | [Practicar](4.Ejercicios/EjercicioCondicional.py) |
| 4 | Bucles | [Leer](2.Informacion/EstructuraIterativa.txt) | [Ver](3.Temas/2_Bucle.py) | [For](4.Ejercicios/EjercicioFor.py) · [While](4.Ejercicios/EjercicioWhile.py) |
| 5 | Listas | [Leer](2.Informacion/EstructuraDatosListas.txt) | [Ver](3.Temas/3_Lista.py) | [Practicar](4.Ejercicios/EjercicioLista.py) |
| 6 | Tuplas | [Leer](2.Informacion/EstructuraDatosTupla.txt) | [Ver](3.Temas/4_Tupla.py) | [Practicar](4.Ejercicios/EjercicioTupla.py) |
| 7 | Conjuntos | [Leer](2.Informacion/EstructuraDatosConjunto.txt) | [Ver](3.Temas/5_Conjuntos.py) | [Practicar](4.Ejercicios/EjercicioConjunto.py) |
| 8 | Diccionarios | [Leer](2.Informacion/EstructuraDatosDiccionario.txt) | [Ver](3.Temas/6_Diccionario.py) | [Practicar](4.Ejercicios/EjercicioDiccionario.py) |
| 9 | Funciones | [Leer](2.Informacion/CrearFunciones.txt) · [Lambda](2.Informacion/FuncionesLambda.txt) | [Ver](3.Temas/7_funciones.py) | [Practicar](4.Ejercicios/EjercicioFunciones.py) |
| 10 | Programación orientada a objetos | [Leer](5.TestPython/Tema5_OrganizacionPOO.txt) | | [Clases](4.Ejercicios/Ejercicio%20creaci%C3%B3n%20de%20clase%20y%20objeto.py) · [Herencia](4.Ejercicios/Ejercicio%20de%20herencia.py) |

## Aplica lo aprendido

- **[Juegos](7.JuegosPython):** piedra, papel o tijera, Sokoban, torres de Hanói y ping pong
- **[Archivos](8.Ficheros):** un programa con menú para crear, leer, modificar y eliminar ficheros
- **[Excel](9.Excel):** lectura y creación de hojas de cálculo con openpyxl
- **Datos:** [análisis con NumPy y pandas](4.Ejercicios/Trabajo%203%20An%C3%A1lisis%20de%20datos.py) y [visualización con Matplotlib y Seaborn](4.Ejercicios/Trabajo%204%20Visualizacion%20de%20datos.py)
- **[Talleres](6.Talleres)** y **[material de evaluación](5.TestPython)**

## ¿Encontraste un error?

Abre un [issue](https://github.com/AugustoAH/FundamentosProgramacion/issues) e indica el archivo, lo que esperabas y lo que ocurrió. Reportar bien un problema también es parte de aprender a programar.

---

Preparado por [Edgar Augusto Andrade Higuera](https://github.com/AugustoAH), docente universitario.
