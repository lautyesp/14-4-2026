# 14-4-2026
# Trabajo Práctico – Relaciones de Jerarquía y Asociaciones en TypeScript

## 1) Implementación en local

Primero se creó un proyecto TypeScript en Visual Studio Code utilizando Node.js.

### Pasos realizados

Inicialización del proyecto:

```bash
npm init -y
```

Instalación de TypeScript:

```bash
npm install typescript ts-node @types/node --save-dev
```

Creación de configuración:

```bash
npx tsc --init
```

Creación del archivo principal:

```bash
index.ts
```

Luego se copió el código del playground de TypeScript dentro del archivo `index.ts` y se ejecutó con:

```bash
npx ts-node index.ts
```

---

# 2) Relaciones de jerarquía

## Herencia

La herencia es una relación donde una clase hija hereda atributos y métodos de una clase padre utilizando `extends`.

### Ejemplo

```ts
class Persona {
  nombre: string;

  constructor(nombre: string) {
    this.nombre = nombre;
  }
}

class Alumno extends Persona {
  curso: string;

  constructor(nombre: string, curso: string) {
    super(nombre);
    this.curso = curso;
  }
}
```

### Explicación

* `Alumno` hereda de `Persona`.
* Alumno puede utilizar propiedades y métodos de Persona.
* Existe una relación jerárquica del tipo:

`Alumno ES UNA Persona`

---

# 3) Implementación de todas las formas de asociación

## Asociación

La asociación ocurre cuando un objeto utiliza otro objeto.

```ts
class Cliente {
  nombre: string;

  constructor(nombre: string) {
    this.nombre = nombre;
  }
}

class Pedido {
  cliente: Cliente;

  constructor(cliente: Cliente) {
    this.cliente = cliente;
  }
}

const cliente1 = new Cliente("Juan");
const pedido1 = new Pedido(cliente1);
```

### Explicación

* Pedido se relaciona con Cliente.
* Ambos pueden existir independientemente.

---

# Agregación

La agregación es una relación débil donde los objetos pueden existir por separado.

```ts
class Jugador {
  nombre: string;

  constructor(nombre: string) {
    this.nombre = nombre;
  }
}

class Equipo {
  jugadores: Jugador[];

  constructor(jugadores: Jugador[]) {
    this.jugadores = jugadores;
  }
}

const jugador1 = new Jugador("Messi");

const equipo = new Equipo([jugador1]);
```

### Explicación

* Jugador puede existir sin Equipo.
* Si Equipo desaparece, Jugador sigue existiendo.

---

# Composición

La composición es una relación fuerte donde un objeto depende completamente de otro.

```ts
class Motor {
  tipo: string;

  constructor(tipo: string) {
    this.tipo = tipo;
  }
}

class Auto {
  motor: Motor;

  constructor() {
    this.motor = new Motor("V8");
  }
}

const auto = new Auto();
```

### Explicación

* Motor existe solamente dentro de Auto.
* Si Auto desaparece, también desaparece Motor.

---

# Dependencia

La dependencia ocurre cuando un objeto usa otro temporalmente.

```ts
class Impresora {
  imprimir(texto: string) {
    console.log(texto);
  }
}

class Documento {
  generar(impresora: Impresora) {
    impresora.imprimir("Documento generado");
  }
}

const impresora = new Impresora();
const documento = new Documento();

documento.generar(impresora);
```

### Explicación

* Documento utiliza Impresora solamente durante la ejecución del método.

---

# 4) Desarrollo pegado en Google Sheets

El desarrollo fue realizado y luego copiado en el documento solicitado de Google Sheets.

---

# 5) Diferencia en tiempo de ejecución entre Composición y Agregación

## Composición

En composición, el objeto contenido se crea y destruye junto con el objeto principal.

### Características

* Relación fuerte.
* Mayor acoplamiento.
* Más control sobre el ciclo de vida.
* Mayor creación y destrucción de objetos.

### Rendimiento

Puede consumir un poco más de memoria y procesamiento debido a la creación automática de objetos internos.

---

## Agregación

En agregación, los objetos pueden existir independientemente.

### Características

* Relación débil.
* Menor acoplamiento.
* Reutilización de objetos.
* Más flexible.

### Rendimiento

Generalmente utiliza menos recursos porque reutiliza objetos ya existentes.

---

# Diferencia principal

| Composición           | Agregación             |
| --------------------- | ---------------------- |
| Relación fuerte       | Relación débil         |
| Dependencia total     | Independencia          |
| Mayor acoplamiento    | Menor acoplamiento     |
| Crea objetos internos | Usa objetos existentes |
| Más uso de memoria    | Más reutilizable       |

---

# Conclusión

Las relaciones entre clases permiten modelar correctamente sistemas orientados a objetos. La herencia representa jerarquías, mientras que asociación, agregación, composición y dependencia permiten distintos niveles de relación entre objetos según su grado de dependencia y reutilización.
