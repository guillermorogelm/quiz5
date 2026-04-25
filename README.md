# Taller — Clases, Herencia y Polimorfismo

Nombre: Guillermo Rogel Mora  
Código: 00345296  
NRC: 2684  
Materia: Programación en C++  
Profesor: M. Sc. Jenner Baquero  

---

## Archivos

### rpg.cpp
Motor de entidades RPG construido en un solo archivo. Implementa los cinco bloques del taller:

- Bloque 0: Diferencia entre `struct` y `class`, control de acceso (`public`, `private`, `protected`).
- Bloque 1: Clase base `Personaje` con constructor por lista de inicialización, atributos en `protected:`, método `mostrar()` con `const`, y destructor virtual.
- Bloque 2: Clases `Guerrero` y `Mago` que heredan de `Personaje`. Cada una llama al constructor del padre en su lista de inicialización y define sus propios atributos y métodos.
- Bloque 3: Función `atacar()` declarada `virtual` en `Personaje` y redefinida con `override` en `Guerrero` y `Mago`.
- Bloque 4: Motor polimórfico con `vector<Personaje>`, `new`/`delete`, y un solo bucle que despacha `atacar()` sin ningún `if/else` por tipo.
- Bloque 5 (desafío): Clase `Arquero` agregada sin modificar ninguna clase existente. Hereda de `Personaje`, tiene sus propios atributos `arco_` y `precision_`, y aparece automáticamente en el bucle de combate.
