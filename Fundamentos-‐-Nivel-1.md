# 🎯 Objetivo
Dominar los conceptos fundamentales necesarios para el desarrollo backend, incluyendo la lógica de programación, estructuras de datos, manejo de excepciones, POO, lenguajes backend y bases de datos.

## Habilidades Core
* Aplicar lógica de programación estructurada.
* Utilizar estructuras de datos apropiadas.
* Implementar manejo de excepciones.
* Aplicar principios de POO.
* Seleccionar lenguajes backend según contexto.
* Diseñar y hacer operaciones con bases de datos.

# 🧠 1.1 Lógica de programación
## Condicionales 
Estructuras que permiten tomar decisiones en el código basadas en condiciones específicas. Son la base para crear flujos de control inteligentes que respondan a diferentes situaciones.
## 🔁 Ciclos
Permiten ejecutar bloques de código repetidamente, automatizando tareas y procesando grandes volúmenes de datos de manera eficiente.
## 🧰 Funciones
Bloques de código reutilizables que realizan tareas específicas. Mejoran la modularidad, mantenibilidad y evitan la duplicación de código.
## 🔁 Funciones Recursivas
Funciones que se llaman a sí mismas para resolver problemas dividiéndolos en subproblemas más pequeños hasta llegar a un caso base que detiene la recursión. Fundamentales para procesar estructuras jerárquicas como árboles, calcular factoriales, series y algoritmos de búsqueda y ordenamiento, requiriendo definir claramente la condición de parada para evitar bucles infinitos.

# 1.2 Estructuras de Datos
## 📋 Listas
Colecciones ordenadas de elementos que permiten almacenar múltiples valores de forma secuencial. Ideales para mantener el orden y realizar operaciones iterativas.
## 🗺️ Mapas (Diccionarios)
Estructuras que asocian claves con valores para acceso rápido y eficiente. Perfectos para cachés, configuraciones e índices de búsqueda.
## 🌳 Árboles
Estructura de datos jerárquica compuesta por nodos conectados donde cada nodo tiene un padre (excepto la raíz) y puede tener múltiples hijos. Utilizados para representar jerarquías, sistemas de archivos, árboles de decisión y optimización de búsquedas mediante estructuras como árboles binarios, AVL y B-trees.
## 🔗 Grafos
Estructura de datos que representa relaciones entre elementos mediante nodos (vértices) conectados por enlaces (aristas). Fundamentales para modelar redes sociales, rutas de navegación, dependencias de sistemas y algoritmos de búsqueda como DFS y DFS, pudiendo ser dirigidos, no dirigidos y ponderados o no ponderados.
# ⚠️ 1.3 Excepciones
Mecanismo fundamental para crear aplicaciones robustas y confiables.
Permite:
* Detección temprana de errores
* Recuperación elegante de fallos
* Logging detallado para debugging
* Prevención de crashes del sistema
# 🧑‍💻 1.4 Programación Orientada a Objetos (POO)
Paradigma que organiza el código en objetos con atributos y métodos
* Encapsulación: Ocultar detalles internos
* Herencia: Reutilizar código mediante jerarquías
* Polimorfismo: Múltiples formas de comportamiento
* Abstracción: Simplificar complejidad
# 💻 1.5 Lenguajes de Backend
### Java
* Robusto y empresarial
* Fuerte tipado
* Ecosistema maduro
* Alto rendimiento
### Go
* Alto rendimiento
* Concurrencia nativa
* Sistaxis simple
* Ideal para microservicios
### JavaScript
* Desarrollo full-stack
* Asíncrono por defecto
* Ecosistema NPM amplio
* Ideal para aplicaciones en tiempo real
### Python
* Sintaxis clara y legible
* Framework Django robusto
* Excelente para análisis de datos
* Amplio uso en ciencia y backend
# 🗄️ 1.6 Base de Datos
## SQL (Relacionales)
* Estructura Fija y consistente
* Relaciones entre tablas
* Transacciones ACID
* Consultas complejas optimizadas
## MongoDB (NoSQL)
* Esquema flexible
* Documentos JSON/BSON
* Escalabilidad horizontal
* Consultas rápidas para datos no relacionales
# 🎓 Ejercicios prácticos
## Condicionales, ciclos y funciones
1. Calculadora de IMC 
    * Ingresar peso y estatura.
    * calcular IMC.
    * Mostrar categoría con condicionales.
2. Generador de tablas de multiplicar   
    * Usar ciclos para imprimir tablas del 1 al 12.
3. Conversor de temperaturas
    * Convertir de Celsius a Fahrenheit y viceversa con funciones.
4. Sistema de puntuación de exámenes
    * Leer puntajes, aplicar redondeo y mostrar resultados finales.

## Algoritmos recursivos
5. Cálculo de factorial de un número
    * Usar recursión para implementar `n!`
6. Serie de Fibonacci
    * Recursivo y versión con memoización
7. Potencias matemáticas
    * Implementar sin usar operadores matemáticos directos.
8. Suma recursiva de dígitos
    * Sumar los dígitos de un número hasta obtener un solo dígito.

## Manejo de excepciones
9. Validador de entrada de datos numéricos
    * Pedir edad y rechazar entradas inválidad con `try/except`
10. Calculadora con recuperación de errores
    * Manejar errores por división por cero y entrada inválida.
11. Carga segura de archivos
    * Leer un archivo y manejar excepciones si no existe.

## Estructura de Datos
12. Gestor de tareas con listas y diccionarios
    * Agregar, eliminar y listar tareas con estructuras dinámicas
13. Árbol binario de búsqueda simple (insertar y buscar)
    * Crear nodos e implementar recorrido in-order.
14. Representación de grafos y búsqueda DFS/BFS
    * Crear un grafo no dirigido y recorrerlo
15. Contador de palabras en texto.
    * Usar diccionarios para contar la frecuencia de palabras.

## POO
16. Clase `CuentaBancaria` con depósito y retiro
    * Modelar una cuenta con encapsulamiento y validaciones.
17. Sistema de gestión de estudiantes
    * Crear clases `Estudiante`,`Curso`, etc y relacionarlos.
18. Simulador de gestión entre personajes
    * Clases con atributos y métodos (ataque, defensa)
19. Tienda con carrito de compras
    * Clases para `productos`,`carrito`,`descuentos`.

## Base de datos (SQL y NoSQL)
20. Gestor de contactos en SQLite
    * Crear tabla, insertar, listar y buscar por contactos
21. Consulta de ventas agrupadas por categoría
    * SQL con `GROUP BY`, `SUM`, `ORDER BY`
22. Registro de productos con MongoDB
    * Insertar y consultar productos por categoría
23. Sistema de reserva de citas (MongoDB)
    * Agendar, cancelar y mostrar citas en base a filtros.

## Lenguaje Backend
24. API REST básica en JAva con Spring Boot
    * Crear endpoints para productos (`GET`, `POST`)
25. Servidor web simple en Go
    * Servidor HTTP que devuelve texto y JSON
26. Formulario de contacto con Node.js + Express
    * Recoger datos y guardarlos en MongoDB
27. Conversor de monedas en Python (CLI)
    * Interfaz por consola que convierte valores entre monedas