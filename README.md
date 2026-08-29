# 💻 Curso de Desarrollo de Software

Curso práctico orientado a sentar las bases del desarrollo de software: desde qué es un lenguaje de programación y cómo se relaciona con el hardware, hasta las filosofías y principios que guían el buen código y las herramientas esenciales del oficio (Linux, editores, Git).

## Descripción del curso

El curso se organiza en temarios progresivos. Este README es el programa/índice general y se irá completando con el contenido de cada unidad a lo largo del curso.

## A quién va dirigido

A personas que empiezan en el mundo del desarrollo de software y quieren entender los fundamentos antes de escribir su primera línea de código en serio. No se asumen conocimientos previos de programación.

## Requisitos previos

- 💻 Tener un ordenador en el que poder instalar herramientas (Windows, Linux o macOS).
- 🔥 Constancia y ganas de experimentar: la mejor forma de aprender es probando.

## Índice

- [Lenguajes de programación](#lenguajes-de-programación)
  - [¿Qué es más importante: el Software o el Hardware?](#qué-es-más-importante-el-software-o-el-hardware)
  - [Lenguajes de Bajo Nivel](#lenguajes-de-bajo-nivel)
  - [Lenguajes de Nivel Intermedio](#lenguajes-de-nivel-intermedio)
  - [Lenguajes de Alto Nivel](#lenguajes-de-alto-nivel)
  - [Compiladores e intérpretes](#compiladores-e-intérpretes)
  - [Paradigmas de los lenguajes](#paradigmas-de-los-lenguajes)
- [Principios y Filosofías del Arte de Desarrollar Software](#principios-y-filosofías-del-arte-de-desarrollar-software)
  - [Filosofías](#filosofías)
  - [Principios](#principios)
  - [Open Source](#open-source)
  - [Private Software](#private-software)
  - [Licencias](#licencias)

## 🗣️ Lenguajes de programación

Un lenguaje de programación es el medio con el que le damos instrucciones a la computadora. Este bloque estudia qué son, su proximidad al hardware, sus puntos fuertes y débiles, y las distintas formas de pensar la programación (paradigmas).

### 🖥️ ¿Qué es más importante: el Software o el Hardware?

El hardware es la parte física (procesador, memoria, discos) y el software es la parte lógica (programas, sistemas operativos, aplicaciones). Se necesitan mutuamente: sin hardware el software no existe y sin software el hardware es solo una máquina inerte.

> [!NOTE]
> Una analogía clásica: el hardware es el cuerpo y el software es la mente. Todo el funcionamiento 'inteligente' de una computadora proviene de su software.

En este curso nos centramos en el software: es la parte que podemos crear, modificar y mejorar con conocimiento, y la que convierte una máquina genérica en una herramienta útil.

### 🏗️ Lenguajes de Bajo Nivel

Son los más cercanos a la máquina: cada instrucción se corresponde de forma casi directa con las instrucciones del procesador. Ejemplos: el ensamblador y prácticamente el C.

Un simple *"Hola, mundo!"* demuestra la diferencia de legibilidad:

```asm
; Ensamblador (x86-64, Linux): apenas se acerca al lenguaje humano
section .data
    msg db "Hola, mundo!", 10

section .text
    global _start
_start:
    mov rax, 1          ; syscall de escritura
    mov rdi, 1          ; salida estándar
    mov rsi, msg        ; dirección del mensaje
    mov rdx, 13         ; longitud del mensaje
    syscall
```

```c
// El mismo programa en C, ya más expresivo
#include <stdio.h>

int main(void) {
    printf("Hola, mundo!\n");
    return 0;
}
```

#### Ventajas

- ✅ Control total sobre el hardware (memoria, registros, direcciones).
- ✅ Rendimiento máximo y mínimo consumo de recursos.
- ✅ Permiten entender cómo funciona realmente una computadora.

#### Desventajas

- ❌ Curva de aprendizaje alta y código poco legible.
- ❌ Muy propensos a errores difíciles de detectar (punteros, gestión de memoria).
- ❌ Difíciles de portar entre arquitecturas distintas.

### ⚖️ Lenguajes de Nivel Intermedio

Buscan un equilibrio entre el control del bajo nivel y la comodidad del alto nivel. Ejemplos: C++ y Rust.

```cpp
// C++ mantiene el control fino de la memoria con sintaxis de alto nivel
#include <iostream>

int main() {
    std::cout << "Hola, mundo!\n";
    return 0;
}
```

#### Ventajas

- ✅ Buen equilibrio entre rendimiento y abstracción.
- ✅ Adecuados para sistemas, videojuegos y software de alto rendimiento.
- ✅ Siguen dando acceso al hardware cuando se necesita.

#### Desventajas

- ❌ Gestión de memoria mayoritariamente manual.
- ❌ Mayor complejidad y superficies de error más grandes que los lenguajes de alto nivel.

### 🚀 Lenguajes de Alto Nivel

Se acercan al lenguaje humano: abstraen la complejidad de la máquina. Ejemplos: Python, JavaScript, Java, Kotlin.

```python
# Python: el mismo "Hola, mundo!" en una sola línea legible
print("Hola, mundo!")
```

```javascript
// JavaScript: se ejecuta en cualquier navegador
console.log("Hola, mundo!");
```

#### Ventajas

- ✅ Código legible y fácil de aprender y mantener.
- ✅ Alta productividad y gran ecosistema de librerías.
- ✅ Menos errores típicos de bajo nivel (la gestión de memoria suele ser automática).

#### Desventajas

- ❌ Menor rendimiento y mayor consumo de recursos que los lenguajes de bajo nivel.
- ❌ Menos control directo sobre el hardware.

### 🔄 Compiladores e intérpretes

El código fuente escrito por el programador debe traducirse a código máquina. Esta traducción se hace de tres formas:

- **⚙️ Compiladores:** traducen todo el programa a un ejecutable antes de ejecutarlo (p. ej., C o C++). El resultado tiende a ser más rápido.

  ```c
  // Compilar y ejecutar: gcc hola.c -o hola && ./hola
  #include <stdio.h>

  int main(void) {
      printf("Hola, mundo!\n");
      return 0;
  }
  ```

- **🏃 Intérpretes:** analizan y ejecutan el código línea a línea en el momento (p. ej., Python o JavaScript). Son más flexibles para probar, aunque algo más lentos.

  ```python
  # Ejecutar directamente: python3 hola.py
  print("Hola, mundo!")
  ```

- **🧪 Híbridos:** algunos lenguajes compilan a un bytecode intermedio que luego ejecuta una máquina virtual (p. ej., Java).

  ```java
  // Compilar a bytecode y ejecutar: javac Hola.java && java Hola
  public class Hola {
      public static void main(String[] args) {
          System.out.println("Hola, mundo!");
      }
  }
  ```

### 🧩 Paradigmas de los lenguajes

Un paradigma es una forma de pensar y estructurar el código. Los principales:

- **📋 Imperativo:** se describe paso a paso qué debe hacer el programa.

  ```python
  # Imperativo: le decimos CÓMO hacerlo, paso a paso
  suma = 0
  for numero in range(1, 6):
      suma += numero
  print(suma)  # 15
  ```

- **🏛️ Orientado a objetos:** se organiza el código en clases y objetos que agrupan datos y comportamiento.

  ```python
  # Orientado a objetos: datos y comportamiento juntos en un molde
  class Perro:
      def __init__(self, nombre):
          self.nombre = nombre

      def ladrar(self):
          print(f"{self.nombre} dice: ¡Guau!")

  firulais = Perro("Firulais")
  firulais.ladrar()
  ```

- **🧮 Funcional:** se basa en funciones puras y en evitar efectos secundarios.

  ```python
  # Funcional: transformamos datos sin efectos secundarios
  numeros = [1, 2, 3, 4, 5]
  cuadrados = list(map(lambda x: x * x, numeros))
  print(cuadrados)  # [1, 4, 9, 16, 25]
  ```

- **🗄️ Declarativo:** se describe qué queremos obtener, no cómo.

  ```sql
  -- Declarativo: decimos QUÉ queremos, la base de datos decide CÓMO
  SELECT nombre, edad FROM usuarios WHERE edad >= 18;
  ```

Saber identificar y combinar paradigmas ayuda a escribir código más claro y mantenible, ya que cada uno resuelve mejor determinados problemas.

## 🧠 Principios y Filosofías del Arte de Desarrollar Software

Desarrollar software de calidad no es solo escribir código que funcione: también es escribirlo de forma clara, mantenible y con intención. En esta sección se ven las ideas y normas que guían a los buenos desarrolladores.

### 💭 Filosofías

Son actitudes y consejos generales a la hora de abordar el código.

#### ✂️ KISS — Keep It Simple, Stupid

Mantén las soluciones lo más simples posible. La complejidad innecesaria genera errores y código difícil de mantener.

> 💡 **Ejemplo:** si para leer una fecha basta `fecha.split("-")`, una expresión regular de tres líneas es complejidad injustificada.

#### 🎯 YAGNI — You Aren't Gonna Need It

No construyas funcionalidades "por si acaso". Implementa solo lo que necesitas hoy; adelantarse a necesidades hipotéticas suele ser desperdicio.

> 💡 **Ejemplo:** no añadas un sistema de login "por si algún día el proyecto lo requiere"; cuando lo necesites, lo implementarás con más contexto.

#### 🔁 DRY — Don't Repeat Yourself

No dupliques lógica. Cada conocimiento debe tener una única representación en el código; así, un cambio se hace en un solo lugar.

> 💡 **Ejemplo:** si dos clases calculan el IVA por separado, tarde o temprano actualizarás una y olvidarás la otra. Extrae una función `calcular_iva(precio)` y úsala en ambas.

### 📐 Principios

Son guías más concretas para estructurar el código. El acrónimo **SOLID** resume cinco de los más importantes:

#### 1️⃣ S — Single Responsibility Principle

Cada clase, módulo o función debe tener una única responsabilidad y un único motivo para cambiar.

> 💡 **Ejemplo:** una clase `Usuario` no debería encargarse a la vez de validar sus datos y de enviar correos.

#### 2️⃣ O — Open/Closed Principle

Las entidades de software deben estar abiertas para ser extendidas, pero cerradas para ser modificadas.

> 💡 **Ejemplo:** añade formatos de exportación nuevos con clases que implementen una interfaz `Exportador`, sin tocar el código del exportador que ya funciona.

#### 3️⃣ L — Liskov Substitution Principle

Los subtipos deben poder sustituir a sus tipos base sin alterar el comportamiento correcto del programa.

> 💡 **Ejemplo:** si sustituir una clase `Rectángulo` por su subclase `Cuadrado` rompe el programa, la herencia está mal planteada.

#### 4️⃣ I — Interface Segregation Principle

Mejor interfaces pequeñas y específicas que interfaces grandes y genéricas: los consumidores no deben depender de lo que no usan.

> 💡 **Ejemplo:** mejor dos interfaces `Imprimible` y `Escaneable` que una sola que fuerce a implementar métodos que no se usan.

#### 5️⃣ D — Dependency Inversion Principle

Depende de abstracciones, no de implementaciones concretas, para hacer el código más flexible y testeable.

> 💡 **Ejemplo:** que tu código hable con una abstracción `BaseDeDatos` y no directamente con una clase `MySQL`, así podrás cambiarla sin tocar el resto.

### 🌍 Open Source

Es el software cuyo código fuente es público y se distribuye bajo licencias que permiten usarlo, estudiarlo, modificarlo y compartirlo. Ejemplos: Linux, Python, Git. Conocer el ecosistema *open source* es clave, porque la mayor parte de las herramientas del curso lo son.

### 🔒 Private Software

Es el software cuyo código fuente es cerrado y su uso está restringido por la licencia del propietario. El usuario solo recibe el programa ejecutable y no puede modificarlo ni distribuirlo libremente. Ejemplos: la mayoría del software comercial.

### 📜 Licencias

Toda obra tiene autor y la licencia define qué puede hacer cada uno con ella: usar, copiar, modificar, distribuir, con o sin condiciones.

- ✅ **Permisivas (MIT, Apache, BSD):** muy permisivas; permiten casi todo con apenas condiciones.
- 🔄 **Copyleft (GPL):** permiten usar y modificar, pero las obras derivadas deben distribuirse bajo la misma licencia.
- 🚫 **Propias o cerradas:** restringen el uso, copia y modificación del software.

> [!WARNING]
> Usar software sin respetar su licencia puede acarrear problemas legales. Antes de reutilizar código o herramientas, revisa siempre su licencia.

