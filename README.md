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
- [Temario 1 — Herramientas de Software](#temario-1-herramientas-de-software)
  - [Linux y WSL](#linux-y-wsl)
  - [IDEs y editores de código](#ides-y-editores-de-código)
  - [Repositorios](#repositorios)
  - [GIT](#git)

### 🔧 Git

- [Configuración de Git](#-configuración-de-git)
- [`git init`](#-git-init)
- [Ramas en Git](#-ramas-en-git)
- [Ejercicios prácticos](#-ejercicios-prácticos)
- [`git add` y `git commit`](#-git-add-y-git-commit)
- [`git log` y `git status`](#-git-log-y-git-status)
- [`git checkout` y `git reset`](#-git-checkout-y-git-reset)
- [`git alias`](#-git-alias)
- [Test de conocimientos: Git (parte 1)](#-test-de-conocimientos-git-parte-1)
- [Fichero `.gitignore`](#-fichero-gitignore)
- [`git diff`](#-git-diff)
- [Desplazamiento en una rama](#-desplazamiento-en-una-rama)
- [`git reset --hard` y `git reflog`](#-git-reset---hard-y-git-reflog)
- [`git tag`](#-git-tag)
- [`git branch` y `git switch`](#-git-branch-y-git-switch)
- [`git merge`](#-git-merge)
- [Resolución de conflictos en Git](#-resolución-de-conflictos-en-git)
- [`git stash`](#-git-stash)
- [Reintegración de ramas en Git](#-reintegración-de-ramas-en-git)
- [Eliminación de ramas en Git](#-eliminación-de-ramas-en-git)
- [Test de conocimientos: Git (parte 2)](#-test-de-conocimientos-git-parte-2)

---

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

## 🛠️ Temario 1 — Herramientas de Software

Antes de programar conviene dominar el entorno de trabajo: el sistema operativo, el editor y el control de versiones. Este temario sienta esas bases prácticas.

### 🐧 Linux y WSL

La mayoría del software profesional (servidores, herramientas de desarrollo) está pensado para Linux. Por eso se empieza por el sistema operativo:

- **🐧 Linux:** sistema operativo libre y base de la mayoría de infraestructuras.
- **🪟 WSL (Windows Subsystem for Linux):** permite ejecutar un Linux real desde Windows sin máquinas virtuales, ideal para aprender sin cambiar de sistema.

La terminal será tu aliado en todo el curso. Los primeros pasos suelen ser:

```bash
$ pwd                    # ¿dónde estoy?
$ ls                     # ¿qué hay aquí?
$ mkdir primeros-apuntes # crear una carpeta nueva
$ cd primeros-apuntes    # entrar en ella
```

> [!TIP]
> Para instalarlo en Windows: `wsl --install` desde PowerShell como administrador y reiniciar.

### ✍️ IDEs y editores de código

Son las herramientas donde se escribe el código. Se diferencian en su peso y sus funciones:

- **📝 Editores:** ligeros y personalizables, con resaltado de sintaxis y extensiones (VS Code, Vim, Neovim).
- **🛠️ IDEs:** entornos completos que integran editor, depurador, autocompletado avanzado y más (IntelliJ IDEA, PyCharm, Visual Studio).

La recomendación es empezar con un editor moderno (VS Code o Neovim) e integrarse poco a poco con la terminal.

Desde terminal se abren igual de rápido:

```bash
$ code .   # abre el proyecto actual en VS Code
$ nvim     # abre Neovim
```

### 📦 Repositorios

Un repositorio es el lugar donde se guarda el historial de un proyecto y todos sus archivos, gestionado por un sistema de control de versiones (Git).

#### 🏠 Repositorio Local

Es el que vive en tu propia máquina. Contiene todo el historial de cambios y puedes trabajar sin conexión.

#### ☁️ Repositorio Remoto

Es una copia del repositorio alojada en un servidor (GitHub, GitLab, Bitbucket). Sirve para respaldar el trabajo, colaborar con otras personas y desplegar proyectos.

```bash
$ git remote add origin https://github.com/usuario/mi-proyecto.git
```

### 🌿 GIT

Git es el sistema de control de versiones *de facto*: permite llevar el historial completo de un proyecto, trabajar en ramas y colaborar sin pisarse el trabajo. A lo largo del temario se practican los comandos principales:

#### 🆕 Git init

Crea un repositorio de Git nuevo en el directorio actual. Es el punto de partida de cualquier proyecto.

```bash
$ git init
Initialized empty Git repository in /ruta/al/proyecto/.git/
```

#### 🌿 Git branch

Lista, crea o elimina ramas. Las ramas permiten trabajar en paralelo sin afectar a la línea principal del proyecto.

```bash
$ git branch               # lista las ramas (* marca la actual)
* main
$ git branch nueva-funcion # crea una rama nueva
```

#### 🔀 Git checkout

Cambia de rama o restaura archivos a un estado anterior.

```bash
$ git checkout nueva-funcion
$ git checkout -b otra-rama   # crear y cambiar de rama en un solo paso
```

#### 📊 Git status

Muestra el estado actual del árbol de trabajo: qué archivos han cambiado y cuáles están preparados para su confirmación.

```bash
$ git status
On branch main
        apuntes.txt   # archivo nuevo, aún sin seguimiento
```

#### ✅ Git commit

Registra los cambios preparados en el historial, con un mensaje que describe qué se hizo y por qué.

```bash
$ git add apuntes.txt
$ git commit -m "feat: añadir apuntes del temario 1"
```

#### ⚙️ Git config

Gestiona la configuración de Git: nombre de usuario, correo electrónico, editor, etc. Hay que configurarlo antes del primer commit.

```bash
$ git config --global user.name  "Tu Nombre"
$ git config --global user.email "tu@email.com"
```

#### 📜 Git log

Muestra el historial de confirmaciones, con su autor, fecha y mensaje.

```bash
$ git log --oneline
a1b2c3d feat: añadir apuntes del temario 1
9f8e7d6 docs: corregir enlaces del índice
```

#### 🔍 Git diff

Compara diferencias entre versiones, ramas o el estado actual sin confirmar. Es la mejor herramienta para revisar los propios cambios.

```bash
$ git diff            # cambios aún no confirmados
$ git diff --staged   # cambios que ya han sido preparados (staged)
```

#### 🧬 Git merge

Integra los cambios de una rama en otra. Permite incorporar el trabajo de una rama a la línea principal.

```bash
# estando en la rama principal (main)
$ git merge nueva-funcion
```

#### ⏪ Git reset

Deshace confirmaciones o mueve el puntero de la rama a un estado anterior. Hay que usarlo con cuidado para no perder trabajo.

```bash
$ git reset --soft HEAD~1  # deshace el último commit y conserva los cambios
$ git reset --hard HEAD~2  # ⚠️ regresa dos commits y descarta los cambios intermedios
```

#### 📤 Git push

Sube las confirmaciones locales al repositorio remoto.

```bash
$ git push origin main
```

#### 📥 Git fetch

Descarga los cambios existentes en el repositorio remoto sin aplicarlos todavía en la rama de trabajo.

```bash
$ git fetch origin   # descarga los cambios remotos sin mezclarlos
```

#### 📋 Git clone

Copia un repositorio remoto completo a la máquina local, con todo su historial, lista para trabajar.

```bash
$ git clone https://github.com/usuario/mi-proyecto.git
```

---

# 🚀 Git

## Configuración de Git

> [!NOTE]
> Esta sección es un **how-to**: configura Git una vez y olvídate. Se hace antes de crear tu primer repositorio.

### Qué es

Git necesita saber **quién eres** para que cada commit quede firmado con tu nombre y tu correo. Además, puedes personalizar el editor, los colores y los aliases que se aplicarán a todos tus proyectos.

Toda esa información se guarda en un fichero de configuración. Existen tres niveles:

| Nivel      | Alcance                    | Dónde se guarda                     |
| ---------- | -------------------------- | ----------------------------------- |
| `--system` | Todo el ordenador          | Fichero de sistema                  |
| `--global` | Tu usuario (todos los repos) | `~/.gitconfig` (Linux/macOS) o `%USERPROFILE%\.gitconfig` (Windows) |
| (local)    | Solo el repositorio actual | `.git/config` de ese proyecto       |

### Cuándo configurarlo

- **Una vez al instalar Git**: define tu nombre y tu correo globales.
- **Por proyecto**: cuando un proyecto concreto deba usar otro nombre/correo.

### Configuración básica

Define tu identidad (indispensable para poder hacer commits):

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tucorreo@example.com"
```

Comprueba la configuración actual:

```bash
git config --list
git config user.name
git config user.email
```

### Personalizar el editor

```bash
git config --global core.editor "code --wait"   # VS Code
git config --global core.editor "nano"          # Nano
git config --global core.editor "vim"           # Vim
```

### Color y presentación

```bash
git config --global color.ui auto
```

### Consejos

> [!WARNING]
> Usa el correo que quieras que aparezca **públicamente** en tus commits. Si usas GitHub, considera el correo de privacidad que ofrece la plataforma, sobre todo en proyectos públicos.

> [!TIP]
> Para configurar un nombre/correo distintos **solo en un proyecto**, entra en su carpeta y ejecuta los mismos comandos pero **sin** `--global`.

> [!TIP]
> Revisa toda tu configuración con `git config --list` y, si necesitas eliminar una clave, usa `git config --global --unset <clave>`.

### Ejercicio

1. Ejecuta `git config --global user.name "Tu Nombre"` y `git config --global user.email "tu@correo.com"`.
2. Comprueba con `git config --list` que quedan guardados.
3. Decídete por un editor y configúralo con `core.editor`.

---

## `git init`

> [!NOTE]
> Esta sección es un **tutorial**: escribe los comandos mientras lees para interiorizar el flujo.

### Qué es

`git init` es el comando que **convierte una carpeta normal en un repositorio de Git**. A partir de ese momento, Git empieza a registrar la historia de los cambios de todos los ficheros de ese proyecto.

Al ejecutarlo, Git crea una carpeta oculta llamada `.git` que guarda toda la información interna: versiones, ramas, configuraciones y referencias. Esa carpeta es el "cerebro" del repositorio.

### Cuándo usarlo

- Cuando empiezas **un proyecto nuevo** y quieres controlar sus versiones desde el principio.
- Cuando quieres **convertir en repositorio** una carpeta que ya tiene ficheros.

> [!WARNING]
> Solo necesitas ejecutar `git init` **una vez por proyecto**. No lo repitas por cada carpeta, o crearás repositorios anidados por error.

### Sintaxis y ejemplos

```bash
# Dentro de la carpeta del proyecto
git init
```

Git responderá con algo parecido a:

```text
Initialized empty Git repository in /ruta/al/proyecto/.git/
```

Puedes comprobar que todo ha funcionado con `git status`:

```bash
git status
```

### Consejos

> [!TIP]
> Si usas una terminal de Git (Git Bash en Windows, terminal en Linux/macOS), escribe `git --version` primero para confirmar que Git está instalado.

### Ejercicio

1. Crea una carpeta llamada `mi-proyecto` y entra en ella.
2. Ejecuta `git init`.
3. Ejecuta `git status` y observa el mensaje.
4. Escribe `ls -a` (Linux/macOS) o `dir /a` (Windows) para ver la carpeta `.git`.

---

## Ramas en Git

> [!NOTE]
> Esta sección es una **explicación**: entiende el concepto antes de usar los comandos.

### Qué es

Una **rama** (branch) es una línea de trabajo independiente dentro de un repositorio. Imagina el historial de tu proyecto como un árbol: el tronco principal recibe el nombre de `main` (antes se llamaba `master`), y de él pueden salir ramas secundarias.

Cada rama tiene su propia versión del código. Puedes trabajar en una rama sin afectar a lo que hay en `main` o en otras ramas, y más adelante unirlas de nuevo.

Cuando creas un repositorio, Git crea automáticamente la rama por defecto, normalmente `main`.

### Cuándo usarlo

- Para **desarrollar una funcionalidad nueva** sin romper lo que ya funciona.
- Para **experimentar** con ideas y descartarlas sin consecuencias.
- Para que **varias personas** trabajen a la vez en el mismo proyecto sin pisarse.

### Cómo funcionan las ramas por dentro

Una rama es, en realidad, un **puntero a un commit** (una instantánea del proyecto). Cuando haces un commit nuevo en la rama activa, el puntero avanza. El puntero que marca en qué rama te encuentras ahora se llama `HEAD`.

```text
      main
       │
       ●───●───●───●  ← historia compartida
                      │
                      ●───●  ← rama feature (nueva funcionalidad)
```

### Consejos

> [!TIP]
> La rama `main` se considera el código "estable" que debería funcionar siempre. Trata de no romperla: haz tus desarrollos en ramas aparte.

> [!WARNING]
> No confundas rama con *fork*. Un *fork* es una copia del proyecto en **otro** repositorio; una rama vive **dentro** del mismo repositorio.

---

## Ejercicios prácticos

> [!NOTE]
> Esta sección es un **tutorial** práctico: una serie de ejercicios que repasan los comandos básicos visto hasta ahora. Empieza desde una carpeta vacía nueva.

### Qué es

Una colección de ejercicios guiados para que pongas en práctica lo aprendido. El objetivo es que te acostumbres a combinar los comandos básicos de Git sin miedo.

### Ejercicio 1: Crea tu primer repositorio

```bash
mkdir mi-practica
cd mi-practica
git init
```

### Ejercicio 2: Primeros commits

Crea un fichero `hola.txt`, añádelo al área de preparación y haz un commit:

```bash
echo "Hola mundo" > hola.txt
git add hola.txt
git commit -m "docs: añadir hola.txt"
```

### Ejercicio 3: Observa el historial

```bash
git status
git log --oneline
```

¿Cuántos commits aparecen? deberías ver el que acabas de crear.

### Ejercicio 4: Modifica y registra

Abre `hola.txt`, añade una segunda línea, y vuelve a preparar y confirmar el cambio:

```bash
git add .
git commit -m "docs: ampliar hola.txt"
git log --oneline
```

### Consejos

> [!TIP]
> Haz un commit tras cada cambio pequeño. Es más fácil volver atrás cuando la historia está bien troceada.

---

## `git add` y `git commit`

> [!NOTE]
> Esta sección es un **tutorial**: lee y ejecuta a la vez.

### Qué es

Git separa el trabajo en tres zonas:

```text
Working directory  →  Staging area  →  Repositorio
(tus ficheros)       (preparación)     (historia)
```

- **`git add`**: mueve los cambios desde tu carpeta de trabajo al **área de preparación** (staging). Le dices a Git "estos ficheros quiero incluirlos".
- **`git commit`**: guarda de forma permanente, en el historial, todo lo que está preparado. Crea una **instantánea** (un commit) con un mensaje descriptivo.

### Cuándo usarlo

- `git add` cada vez que **modifiques o crees** un fichero y quieras incluirlo en el próximo commit.
- `git commit` cuando tengas un **cambio completo y coherente** que quieras guardar.

### Sintaxis y ejemplos

Añadir un fichero concreto:

```bash
git add index.html
```

Añadir varios:

```bash
git add index.html estilos.css
```

Añadir todo lo que haya cambiado:

```bash
git add .
```

Hacer el commit:

```bash
git commit -m "feat: añadir página de inicio"
```

> [!TIP]
> Usa el formato de **conventional commits**: `tipo: descripción`. Los tipos más comunes son `feat` (nueva funcionalidad), `fix` (corrección), `docs` (documentación) y `refactor` (reestructurar código sin cambiar su comportamiento).

### Consejos

> [!WARNING]
> `git add .` lo añade **todo**, incluso ficheros que no querías. Usa `git status` antes para revisar qué hay pendiente.

> [!TIP]
> El mensaje de commit debe explicar **qué** has hecho y **por qué**. Evita mensajes como "cambios" o "commit".

### Ejercicio

1. Crea un fichero nuevo.
2. Añádelo con `git add`.
3. Comprueba con `git status` que aparece en el área de preparación.
4. Haz un commit con un mensaje descriptivo.

---

## `git log` y `git status`

> [!NOTE]
> Esta sección es una **referencia**: tabla de opciones para consultar el estado del repositorio.

### Qué es

- **`git log`**: muestra el **historial de commits**, desde el más reciente al más antiguo. Cada commit aparece con su identificador (hash), autor, fecha y mensaje.
- **`git status`**: muestra el **estado actual** de tu carpeta de trabajo: qué ficheros están sin seguimiento, modificados o preparados para el próximo commit.

Son los dos comandos de "lectura" más usados y tu mejor aliado para orientarte.

### `git status`

```bash
git status
```

Respuesta típica:

```text
On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
	modified:   hola.txt

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	nuevo.txt
```

- **Untracked files**: ficheros que Git aún no sigue.
- **Changes to be committed**: ficheros ya en el área de preparación.
- **Changes not staged**: ficheros modificados pero sin preparar.

### `git log`

```bash
git log
```

```text
commit a1b2c3d4e5f6...
Author: Ana <ana@example.com>
Date:   Tue Sep 1 12:00:00 2026

    docs: añadir hola.txt
```

Opciones más usadas:

| Comando                | Qué hace                                       |
| ---------------------- | ---------------------------------------------- |
| `git log --oneline`    | Cada commit en una línea abreviada             |
| `git log --stat`       | Ficheros y líneas cambiadas por commit         |
| `git log -p`           | El detalle completo de cada cambio             |
| `git log --author="Ana"` | Filtra los commits de un autor               |
| `git log --graph`      | Dibuja las ramas en forma de grafo             |

> [!TIP]
> `git log --oneline --graph` es una vista rápida y visual del historial, ideal para entender las ramas.

---

## `git checkout` y `git reset`

> [!NOTE]
> Esta sección es un **how-to**: pasos para resolver tareas concretas.
> Cuidado: hoy en día `git switch` y `git restore` son los comandos recomendados para muchos de estos casos, pero `git checkout` y `git reset` siguen siendo totalmente válidos y muy habituales.

### Qué es

- **`git checkout`**: sirve para **cambiar de rama** o para **restaurar un fichero** a un estado anterior.
- **`git reset`**: sirve para **mover** el puntero de la rama actual a un commit anterior, "deshaciendo" commits o preparaciones.

### Cambiar de rama

```bash
git checkout main
git checkout feature
```

> [!TIP]
> Para cambiar de rama se recomienda ahora `git switch`. Lo verás en detalle en la sección [`git branch` y `git switch`](#-git-branch-y-git-switch).

### Deshacer la preparación de un fichero

Si has hecho `git add` y quieres sacar un fichero del área de preparación pero conservar los cambios:

```bash
git reset HEAD index.html
```

> [!TIP]
> Para esto también puedes usar `git restore --staged index.html`.

### Deshacer un commit (blando, conservando cambios)

```bash
git reset --soft HEAD~1
```

`--soft` deshace el último commit pero deja los cambios en el área de preparación.

### Deshacer un commit (mixto, conservando cambios)

```bash
git reset HEAD~1
```

El modo por defecto (mixto) deshace el commit y deja los cambios en la carpeta de trabajo, sin preparar.

> [!WARNING]
> Nada de esto debe usarse para deshacer commits **que ya hayas compartido** en un repositorio remoto. Si la historia ya está publicada, usa `git revert` en su lugar.

---

## `git alias`

> [!NOTE]
> Esta sección es un **how-to**: crea atajos para los comandos que más usas.

### Qué es

Un **alias** es un nombre corto que te inventas para referirte a un comando largo de Git. En lugar de escribir `git status` cada vez, defines el alias `st` y escribes `git st`.

### Cuándo usarlo

- Cuando repites **el mismo comando** una y otra vez.
- Cuando quieres unificar en uno varios comandos con `!` (ejecutar comandos del shell).

### Sintaxis y ejemplos

Para crear un alias:

```bash
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.lg "log --oneline --graph"
```

Ahora puedes escribir:

```bash
git st
git co
git br
git lg
```

> [!TIP]
> Muchos alias populares (como `hist`, `unstage`, `last`) ya circulan en internet. Puedes copiarlos, pero entiende qué hacen antes de usarlos.

### Consejos

> [!NOTE]
> Los alias que defines con `--global` se aplican a **todos** tus repositorios. Los defines sin `--global` dentro de una carpeta de proyecto y solo valen para ese repositorio.

### Ejercicio

1. Define un alias `lg` para `log --oneline --all --graph`.
2. Crea un commit y ejecuta `git lg`.
3. Prueba a definir tu propio alias para un comando que uses a menudo.

---

## Test de conocimientos: Git (parte 1)

> [!NOTE]
> Esta sección es una **evaluación**: comprueba lo que has aprendido. Intenta responder sin consultar.

### Pregunta 1

¿Qué comando convierte una carpeta normal en un repositorio de Git?

**a)** `git start`
**b)** `git init`
**c)** `git new`
**d)** `git create`

### Pregunta 2

¿Para qué sirve `git add`?

**a)** Para guardar cambios definitivamente.
**b)** Para mover ficheros al área de preparación.
**c)** Para borrar ficheros.
**d)** Para crear un repositorio.

### Pregunta 3

¿Cuál de estos es un formato correcto de commit convencional?

**a)** `commit hola`
**b)** `git commit hola`
**c)** `feat: añadir login`
**d)** `arreglar esto ahora`

### Pregunta 4

¿Qué comando muestra el historial de commits?

**a)** `git status`
**b)** `git diff`
**c)** `git log`
**d)** `git add`

### Pregunta 5

¿Qué significa que un fichero aparezca como *untracked* en `git status`?

**a)** Que Git lo está siguiendo pero no versionado.
**b)** Que Git aún no lo sigue.
**c)** Que está borrado.
**d)** Que contiene un error.

### Soluciones

1. **b)** `git init` — prepara la carpeta para que Git registre su historia.
2. **b)** Mueve los cambios al área de preparación (staging).
3. **c)** `feat: añadir login` — sigue el formato `tipo: descripción`.
4. **c)** `git log` — muestra el historial de commits.
5. **b)** Que Git aún no lo sigue y no registrará sus cambios hasta que lo añadas con `git add`.

---

## Fichero `.gitignore`

> [!NOTE]
> Esta sección es un **tutorial**: crea tu propio fichero `.gitignore`.

### Qué es

El fichero **`.gitignore`** le dice a Git qué ficheros o carpetas **debe ignorar**, es decir, no seguir y no registrar en la historia. Se coloca en la raíz del proyecto.

### Cuándo usarlo

- Para **ficheros temporales** o de caché (`*.tmp`, `.DS_Store`).
- Para **dependencias** que se regeneran (`node_modules/`, `vendor/`).
- Para **credenciales y configuraciones locales** (`.env`, claves).
- Para **carpetas de compilación** (`dist/`, `build/`).

### Sintaxis y ejemplos

```gitignore
# Comentario
node_modules/
build/
dist/

# Cualquier fichero con esta extensión
*.log
*.tmp

# Un fichero concreto
.env
config.local.js

# Todo dentro de una carpeta, conservando la carpeta
carpeta/*

# Negación (no ignorar esto aunque cumpla el patrón de arriba)
!important.log
```

### Consejos

> [!WARNING]
> Una vez que un fichero ya está siendo seguido por Git, añadirlo a `.gitignore` **no** lo dejará de seguir. Debes quitarlo del seguimiento con `git rm --cached <fichero>`.

> [!TIP]
> Hay plantillas de `.gitignore` por lenguaje (Python, Node, etc.) en la web de GitHub. Puedes usarlas como punto de partida.

### Ejercicio

1. Crea un fichero `secreto.env` con un contenido cualquiera.
2. Crea un `.gitignore` que ignore `*.env`.
3. Ejecuta `git status` y confirma que `secreto.env` ya no aparece como *untracked*.

---

## `git diff`

> [!NOTE]
> Esta sección es una **referencia**: aprende a leer los cambios entre versiones.

### Qué es

**`git diff`** muestra las **diferencias** entre dos versiones del código. Es el comando con el que revisas exactamente qué líneas se han añadido, modificado o eliminado antes de hacer un commit.

### Variantes principales

```bash
# Cambios sin preparar (working directory frente a staging)
git diff

# Cambios ya preparados (staging frente al último commit)
git diff --staged

# Entre dos commits
git diff <hash1> <hash2>

# Entre una rama y otra
git diff main..feature
```

### Cómo leer la salida

```diff
diff --git a/hola.txt b/hola.txt
index a1b2c3d..e4f5g6h 100644
--- a/hola.txt
+++ b/hola.txt
@@ -1 +1,2 @@
 Hola mundo
+Más contenido nuevo
```

- Líneas que empiezan con `+` son **añadidas**.
- Líneas que empiezan con `-` son **eliminadas**.
- El bloque `@@ -1 +1,2 @@` indica la posición de los cambios.

> [!TIP]
> Para una comparación visual más amigable prueba `git diff --color` (activado por defecto en la mayoría de terminales) o `git diff --stat`, que resume qué ficheros han cambiado y cuántas líneas.

---

## Desplazamiento en una rama

> [!NOTE]
> Esta sección es un **how-to**: muévete por la historia de una rama.

### Qué es

El "desplazamiento" consiste en **movernos a lo largo del historial de una rama**, escogiendo en qué punto queremos estar. Como cada commit es una instantánea, podemos viajar a cualquiera de ellos mediante su hash o mediante referencias relativas.

### Cuándo usarlo

- Para **inspeccionar** el estado del proyecto en un momento pasado.
- Para **comparar** con una versión anterior.
- Para **recuperar** archivos desde un commit antiguo.

### Referencias relativas

La forma más potente de moverse:

```bash
git checkout HEAD        # el commit actual
git checkout HEAD~1      # un commit antes
git checkout HEAD~2      # dos commits antes
```

### Viajar a un commit concreto con su hash

```bash
git log --oneline
# a1b2c3d (HEAD -> main) último commit
# 9f8e7d6 ...
git checkout 9f8e7d6
```

### Volver al principio de la rama

```bash
git checkout main
```

> [!WARNING]
> Si te desplazas a un commit antiguo y modificas ficheros, Git te avisará de que estás en "estado detached" (HEAD separado). Si haces commits ahí, quedarán colgados y no pertenecerán a ninguna rama.

> [!TIP]
> Para este desplazamiento también es válido `git switch <commit>` en versiones recientes de Git.

---

## `git reset --hard` y `git reflog`

> [!NOTE]
> Esta sección es un **how-to**: deshacer cambios por completo y, si te equivocas, recuperarlo todo.

### Qué es

- **`git reset --hard`**: restaura la rama a un commit concreto **eliminando** los cambios de la carpeta de trabajo y del área de preparación. Todo lo que no esté en ese commit se pierde.
- **`git reflog`**: el "registro de referencias". Git guarda un diario de **todos** los movimientos de `HEAD`, incluso los commits que creías perdidos tras un `reset --hard`.

### Cuándo usarlo

- `git reset --hard` cuando quieras **descartar del todo** cambios no deseados.
- `git reflog` cuando quieras **recuperar** algo que descartaste por accidente.

### `git reset --hard`

```bash
# Volver al estado del commit anterior descartando todo
git reset --hard HEAD~1

# Volver a un commit concreto descartando todo
git reset --hard <hash>
```

> [!WARNING]
> `git reset --hard` **borra de forma irreversible** los cambios de tu carpeta de trabajo. Asegúrate de estar seguro antes de ejecutarlo.

### `git reflog`

```bash
git reflog
```

```text
a1b2c3d (HEAD -> main) HEAD@{0}: commit: docs: añadir nota
9f8e7d6 HEAD@{1}: reset: moving to HEAD~1
...
```

Cada entrada guarda un hash. Si perdiste un commit tras un `reset --hard`, localiza su hash en el `reflog` y recupéralo:

```bash
git reset --hard <hash>
```

### Consejos

> [!TIP]
> El `reflog` solo existe de forma local. Si borraste algo **que ya estaba en el repositorio remoto**, deberás recuperarlo desde allí, no desde el `reflog`.

---

## `git tag`

> [!NOTE]
> Esta sección es una **referencia**: crea marcas permanentes en la historia.

### Qué es

Una **etiqueta** (tag) es un **marcador con nombre** que apunta a un commit concreto. Es como poner una chincheta en un punto del historial. Se usa normalmente para señalar **versiones publicadas** del proyecto (v1.0, v2.3, etc.).

### Cuándo usarlo

- Para marcar **versiones released/lanzamientos**.
- Para señalar **hitos importantes** del proyecto.

### Sintaxis y ejemplos

Crear una etiqueta ligera (solo un puntero):

```bash
git tag v1.0.0
```

Crear una etiqueta anotada (con mensaje, autor y fecha):

```bash
git tag -a v1.0.0 -m "Primera versión estable"
```

Ver las etiquetas existentes:

```bash
git tag
```

Viajar a una etiqueta:

```bash
git checkout v1.0.0
```

> [!TIP]
> Una etiqueta anotada (`-a`) guarda metadatos y se recomienda para versiones. Las etiquetas ligeras sirven como simples marcadores rápidos.

> [!NOTE]
> A diferencia de las ramas, los tags **no avanzan** con nuevos commits: quedan fijos apuntando al commit que marcaron.

---

## `git branch` y `git switch`

> [!NOTE]
> Esta sección es un **tutorial**: crea ramas y muévete entre ellas.

### Qué es

- **`git branch`**: administra las ramas del repositorio: las lista, las crea y las elimina.
- **`git switch`**: cambia de rama. Es el comando moderno que sustituye a `git checkout` para cambiar de rama.

### `git branch`

```bash
# Listar ramas (la activa lleva un asterisco)
git branch

# Crear una rama nueva (sin moverse a ella)
git branch feature-login

# Listar con detalle (último commit de cada una)
git branch -v
```

### `git switch`

```bash
# Cambiar a una rama existente
git switch feature-login

# Crear una rama y moverse a ella de una vez
git switch -c feature-login

# Volver a una rama anterior
git switch -
```

### Flujo típico

```bash
git switch main          # situarse en main
git switch -c feature    # crearla y entrar en ella
# ... trabajar ...
git switch main          # volver a main
```

> [!WARNING]
> No puedes cambiar de rama con cambios sin guardar. Antes de hacer `git switch`, haz commit, stash o descarta los cambios.

> [!TIP]
> El atajo `git switch -c` equivale a `git checkout -b`. Usa el que te resulte más cómodo.

### Ejercicio

1. Crea una rama `feature-ejercicio` con `git switch -c`.
2. Ejecuta `git branch` y observa el asterisco.
3. Haz un commit en esa rama.
4. Vuelve a `main` y comprueba que el commit no está allí.

---

## `git merge`

> [!NOTE]
> Esta sección es una **referencia**: integra una rama en otra.

### Qué es

**`git merge`** une el historial de una rama con otra. Toma los cambios de la rama indicada y los incorpora a la rama actual donde te encuentras.

### Cuándo usarlo

- Cuando has **terminado una funcionalidad** en una rama aparte y quieres integrarla en `main`.
- Cuando quieres **traer** a tu rama los últimos cambios de `main`.

### Cómo funciona

El merge se ejecuta **estando situado en la rama receptora**:

```bash
git switch main
git merge feature-login
```

Git busca el punto en común (el "ancestro común") entre ambas ramas y une los cambios.

### Tipos de merge

- **Fast-forward**: si `main` no ha avanzado desde que salió la rama, Git solo mueve el puntero hacia delante. No se crea commit adicional.
- **Merge de tres vías**: si ambas ramas han avanzado, Git crea un **commit de fusión** que une ambos historiales.

### Comprobar qué ramas has fusionado ya

```bash
git branch --merged
git branch --no-merged
```

> [!WARNING]
> Si ambas ramas han modificado **las mismas líneas** de un fichero, Git no puede unirlas solo y aparecerá un **conflicto**. Lo resolverás en la siguiente sección.

> [!TIP]
> Usa `git merge --no-ff` si quieres forzar siempre un commit de fusión, útil para dejar claro en el historial que había una rama.

---

## Resolución de conflictos en Git

> [!NOTE]
> Esta sección es un **how-to**: pasos para resolver conflictos sin miedo.

### Qué es

Un **conflicto** ocurre cuando un `merge` (o un rebase) no puede unir automáticamente cambios de dos ramas porque **ambas modificaron las mismas líneas** de un fichero. Git te pide que decidas qué versión queda.

### Cuándo aparece

- Al hacer `git merge` o `git pull` cuando toca las mismas zonas del código.
- Al querer aplicar cambios que se solapan.

### Cómo detectarlo

```bash
git status
```

```text
both modified:   index.html
```

Y en el fichero aparecen marcadores de conflicto:

```diff
<<<<<<< HEAD
versión de la rama actual
=======
versión de la otra rama
>>>>>>> feature-login
```

### Pasos para resolverlo

1. **Abre** el fichero con tu editor.
2. **Edita** el bloque: conserva lo que quieras de cada parte y elimina los marcadores `<<<<<<<`, `=======` y `>>>>>>>`.
3. **Añade** el fichero resuelto al área de preparación:

```bash
git add index.html
```

4. **Completa** el merge:

```bash
git commit
```

Git, el mensaje de commit de fusión vendrá ya preparado.

### Consejos

> [!TIP]
> Antes de un merge, haz `git status` y asegúrate de que no tienes cambios sin guardar. Y no temas los conflictos: son parte normal del trabajo en equipo.

> [!WARNING]
> No resuelvas un conflicto eliminando sin más un lado. Lee ambos cambios y entiende cuál es el correcto, o puedes perder código valioso.

---

## `git stash`

> [!NOTE]
> Esta sección es un **how-to**: guarda temporalmente tu trabajo a medias.

### Qué es

**`git stash`** guarda de forma temporal los cambios que tienes en la carpeta de trabajo (sin hacer commit) y deja el proyecto limpio. Es como meter tu trabajo a medias en un cajón para recuperarlo luego.

### Cuándo usarlo

- Cuando necesitas **cambiar de rama** pero tienes cambios sin terminar.
- Cuando quieres **ir a correcciones urgentes** sin perder tu trabajo.
- Cuando quieres **probar algo** con un estado limpio.

### Sintaxis y ejemplos

Guardar los cambios:

```bash
git stash
```

Guardar **incluyendo** ficheros sin seguimiento (nuevos):

```bash
git stash -u
```

Ver lo guardado:

```bash
git stash list
```

Recuperar el último stash (y eliminarlo de la lista):

```bash
git stash pop
```

Recuperarlo sin eliminarlo:

```bash
git stash apply
```

Eliminar un stash:

```bash
git stash drop
```

### Consejos

> [!WARNING]
> `git stash pop` aplica el stash y lo elimina. Si solo quieres recuperarlo y conservarlo en la lista, usa `git stash apply`.

> [!TIP]
> Aplica un stash concreto indicando su nombre de la lista: `git stash apply stash@{1}`.

---

## Reintegración de ramas en Git

> [!NOTE]
> Esta sección es un **how-to**: estrategias para volver a unir ramas con `main`.

### Qué es

La **reintegración** es el proceso de traer los cambios de una rama de desarrollo de vuelta a la rama principal (`main`), una vez que la funcionalidad está terminada y probada. Es la parte final del trabajo con ramas.

### Estrategias para reintegrar

**1. Merge directo**

```bash
git switch main
git merge feature-login
```

**2. Merge con `--no-ff`** (siempre crea commit de fusión)

```bash
git merge --no-ff feature-login
```

**3. Rebase antes de merge** (historial lineal)

Reescribe los commits de la rama sobre `main` y después haz un fast-forward:

```bash
git switch feature-login
git rebase main
git switch main
git merge feature-login
```

### Cuándo usar cada una

- **Merge directo**: sencillo, conserva la historia tal cual.
- **`--no-ff`**: claro en equipos, deja constancia del momento de integración.
- **Rebase**: historial lineal y limpio, ideal para unificar la rama con lo último de `main`. Úsalo solo en ramas que no compartas con otros.

> [!WARNING]
> El **rebase** reescribe la historia. Nunca hagas rebase de una rama que ya esté publicada y compartida; en su lugar usa `merge`.

> [!TIP]
> Antes de reintegrar, verifica que los tests pasan y que tu rama está al día con `main` para reducir conflictos.

---

## Eliminación de ramas en Git

> [!NOTE]
> Esta sección es un **how-to**: limpia ramas que ya no necesitas.

### Qué es

Cuando una rama ya se ha **reintegrado** (fusionado) en `main`, deja de aportar valor. Puedes eliminarla para mantener el repositorio limpio y ordenado.

### Cuándo usarlo

- Después de **fusionar** una funcionalidad, para no acumular ramas muertas.
- Cuando una rama quedó **abandonada** y no se va a retomar.

### Sintaxis y ejemplos

Eliminar una rama **ya fusionada**:

```bash
git branch -d feature-login
```

Si Git se queja porque la rama **no está fusionada** y aun así quieres borrarla (perderás sus commits):

```bash
git branch -D feature-login
```

### Ver qué ramas puedes borrar

```bash
# Ramas ya fusionadas con la actual
git branch --merged

# Ramas no fusionadas
git branch --no-merged
```

### Consejos

> [!TIP]
> Usa `-d` (minúscula) siempre que puedas: Git **protege** y se niega a borrar ramas con trabajo no fusionado. Usa `-D` (mayúscula) solo si estás seguro de que pierdes nada.

> [!WARNING]
> Borrar una rama elimina sus commits si no han sido fusionados en ninguna otra rama. Si una rama ya está en el repositorio remoto, su eliminación local no la quita de allí; deberás además gestionarla en el remoto.

---

## Test de conocimientos: Git (parte 2)

> [!NOTE]
> Esta sección es una **evaluación**: repasa el temario de ramas, merges y recuperación. Intenta responder sin consultar.

### Pregunta 1

¿Qué comando crea una rama nueva y te sitúa en ella?

**a)** `git branch feature`
**b)** `git switch -c feature`
**c)** `git add feature`
**d)** `git merge feature`

### Pregunta 2

¿Qué hace `git merge feature-login` cuando estás situado en `main`?

**a)** Borra la rama `feature-login`.
**b)** Une los cambios de `feature-login` en `main`.
**c)** Crea una rama `feature-login` desde `main`.
**d)** Cambia a la rama `feature-login`.

### Pregunta 3

Aparece un conflicto en un merge. ¿Cuál es el primer paso para resolverlo?

**a)** Ejecutar `git merge --abort`.
**b)** Abrir el fichero y editar las partes conflictivas.
**c)** Borrar el repositorio.
**d)** Hacer `git pull`.

### Pregunta 4

¿Qué comando guarda temporalmente cambios sin hacer commit?

**a)** `git stash`
**b)** `git reset`
**c)** `git tag`
**d)** `git diff`

### Pregunta 5

Tras un `git reset --hard` accidental, ¿dónde puedes encontrar el commit que creías perdido?

**a)** En `git log`.
**b)** En `git reflog`.
**c)** En `git status`.
**d)** No se puede recuperar nunca.

### Soluciones

1. **b)** `git switch -c feature` — crea la rama y cambia a ella; la `-c` es de *create*.
2. **b)** Une los cambios de `feature-login` en la rama actual, `main`.
3. **b)** Abrir el fichero y editar las partes conflictivas (luego `git add` y `git commit`).
4. **a)** `git stash` — guarda temporalmente los cambios.
5. **b)** En `git reflog` — registra todos los movimientos de `HEAD`.
