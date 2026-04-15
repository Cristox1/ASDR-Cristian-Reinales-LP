# ASDR - Analizador Sintactico Descendente Recursivo

Este trabajo implementa dos cosas que normalmente se ven juntas en la parte de analisis sintactico de compiladores:

1. **Cálculo de conjuntos Primeros, Siguientes y Prediccion** a partir de una gramática.
2. **Un Analizador Sintáctico Descendente Recursivo** para reconocer cadenas según una gramática.

La idea principal es que los conjuntos primeros, segundos y de prediccion, permiten analizar si una gramática cumple la condición **LL(1)** y, si lo cumple, ayudan a decidir de forma automatica que regla gramatical aplicar con solo mirar el siguiente token. 

---

## ¿Qué es una gramática LL(1)?

Una gramática es **LL1** cuando un analizador descendente puede decidir que regla aplicar usando:

- **L**: lectura de izquierda a derecha.   
- **L**: derivación más a la izquierda.   
- **(1)**: con 1 token de entrada.   

Dicho mas simple: una gramática es LL1 si, en cada no terminal, el parser puede elegir de forma única la regla gramatical correcta mirando solamente el siguiente token.

### Logica para determinar si nuestra gramatica es LL1
Para cada no terminal `A`, las producciones `A -> a1`, `A -> a2`, … deben tener conjuntos de predicción **disjuntos**. Es decir:

- `Prediccion(A -> ai) ∩ Prediccion(A -> aj) = ∅` para todo `i ≠ j`

Si hay intersección, significa que con el mismo token de entrada podría aplicarse mas de una regla. Esto se confirma en la pagina 7 de la diapositiva de la clase.

#### Cómo determina el programa si una gramática es LL1
1. Calcula primeros y siguientes.
2. Construye el conjunto de prediccion para cada regla.
3. Para cada no terminal, compara las predicciones de sus reglas:
   - Si alguna intersección es no vacía, no es LL(1).

---

## Analizador Sintactico Descendente Recursivo - ASDR

El ASDR es un parser que valida una entrada siguiendo una gramática, usando una función por cada no terminal y una función para emparejar terminales, avanzando token por token de forma recursiva.

### Idea general
- Se implementa una función por cada no terminal (`S()`, `A()`, `B()`, `Bp()`, `C()`, `D()`, `E()`).
- Se usa una función auxiliar `emparejar()` para consumir terminales.
- El método `parse()` llama a `S()` (símbolo inicial) y al final exige que el token sea `$` para confirmar que no quedó entrada sin consumir.

### Tokens y lookahead
- tokens: es una lista de strings (por ejemplo: ["dos", "tres", "$"]).
- lookahead(): devuelve el token actual sin consumirlo.
- emparejar("dos"): verifica que el token actual sea "dos"; si lo es, avanza; si no, lanza error.

#### ¿Qué significa que el ASDR acepte una cadena?

Si el programa imprime “Cadena ACEPTADA”, significa que:
- Se pudo derivar la cadena desde `S` siguiendo reglas válidas,
- Se consumieron los tokens de entrada en orden,
- Y al final el parser llegó a `$` sin dejar tokens extra.

---

## Nota: Aceptar una cadena no es lo mismo que ser LL1
Es normal que una gramática no sea LL(1) y aun así un parser acepte ciertas cadenas. En este trabajo:

- `GramaticaASD` muestra si la gramática es LL(1) usando los conjuntos de prediccion.
- `ASDR` está implementado con decisiones por `lookahead` (por ejemplo, en `S()` se prioriza la opción `D E` si ve `uno`).


---

# Solucion

---

## Ejercicio 1

Para este primer ejercicio tenemos esta gramatica:

- S → A B C  
- S → D E  
- A → dos B tres  
- A → ε  
- B → B cuatro C cinco  
- B → ε  
- C → seis A B  
- C → ε  
- D → uno A E  
- D → B  
- E → tres  

El primer paso del ejercicio es eliminar la recursividad por la izquierda de esta gramatica.   

El único no terminal con recursividad por la izquierda inmediata es B, porque tiene la forma:   

- B → B x  
- B → y  

donde:   
- x = cuatro C cinco
- y = ε

La transformación estándar para eliminar recursividad por la izquierda es:

- B → y B'  
- B' → x B' | ε  

Sustituyendo x y y:

- B → ε B'  
- B' → cuatro C cinco B' | ε  

Y como `ε B'` es lo mismo que `B'`, queda:

- B → B'  
- B' → cuatro C cinco B' | ε  

En el programa renombramos `B'` como `Bp`.

### Gramática final usada en el programa (sin recursividad izquierda en B)

- S → A B C  
- S → D E  
- A → dos B tres  
- A → vacio  
- B → Bp  
- Bp → cuatro C cinco Bp  
- Bp → vacio  
- C → seis A B  
- C → vacio  
- D → uno A E  
- D → B  
- E → tres  

### Resultados de la ejecucion del codigo:

```text
=> Calculo de primeros/segundos/predicciones y Comprobacion LL1 

 Conjunto de primeros
Primeros: (A) = {'vacio', 'dos'}
Primeros: (B) = {'vacio', 'cuatro'}
Primeros: (Bp) = {'vacio', 'cuatro'}
Primeros: (C) = {'vacio', 'seis'}
Primeros: (D) = {'vacio', 'cuatro', 'uno'}
Primeros: (E) = {'tres'}
Primeros: (S) = {'vacio', 'tres', 'uno', 'dos', 'seis', 'cuatro'}

Conjunto de siguientes
Siguientes: (A) = {'seis', '$', 'cinco', 'cuatro', 'tres'}
Siguientes: (B) = {'seis', '$', 'cinco', 'tres'}
Siguientes: (Bp) = {'seis', '$', 'cinco', 'tres'}
Siguientes: (C) = {'$', 'cinco'}
Siguientes: (D) = {'tres'}
Siguientes: (E) = {'$', 'tres'}
Siguientes: (S) = {'$'}

Conjuntode predicciones
Predicciones: (S -> A B C               ) = {'$', 'dos', 'seis', 'cuatro'}
Predicciones: (S -> D E                 ) = {'tres', 'cuatro', 'uno'}
Predicciones: (A -> dos B tres          ) = {'dos'}
Predicciones: (A -> vacio               ) = {'seis', '$', 'cinco', 'cuatro', 'tres'}
Predicciones: (B -> Bp                  ) = {'seis', '$', 'cinco', 'cuatro', 'tres'}
Predicciones: (Bp -> cuatro C cinco Bp  ) = {'cuatro'}
Predicciones: (Bp -> vacio              ) = {'$', 'cinco', 'seis', 'tres'}
Predicciones: (C -> seis A B            ) = {'seis'}
Predicciones: (C -> vacio               ) = {'$', 'cinco'}
Predicciones: (D -> uno A E             ) = {'uno'}
Predicciones: (D -> B                   ) = {'cuatro', 'tres'}
Predicciones: (E -> tres                ) = {'tres'}

 Es una gramatica LL1?
La gramática No es LL(1).
Conflictos encontrados:
- En S:
    S -> A B C
    S -> D E
  Interseccion = {'cuatro'}

 Prueba de ASDR con un parser
Entrada: ['dos', 'tres', '$']
Resultado: Cadena ACEPTADA
```

---

## Ejercicio 2

Para el segundo ejercicio tenemos esta gramatica:

- S → B uno  
- S → dos C  
- S → ε  
- A → S tres B C  
- A → cuatro  
- A → ε  
- B → A cinco C seis  
- B → ε  
- C → siete B  
- C → ε  

### Resultados de la ejecucion del codigo:

```text
=> Calculo de primeros/segundos/predicciones y Comprobacion LL1 

 Conjunto de primeros
Primeros: (A) = {'cuatro', 'vacio', 'dos', 'cinco', 'uno', 'tres'}
Primeros: (B) = {'cuatro', 'vacio', 'dos', 'cinco', 'uno', 'tres'}
Primeros: (C) = {'vacio', 'siete'}
Primeros: (S) = {'cuatro', 'vacio', 'dos', 'cinco', 'uno', 'tres'}

Conjunto de siguientes
Siguientes: (A) = {'cinco'}
Siguientes: (B) = {'$', 'cinco', 'uno', 'seis', 'tres', 'siete'}
Siguientes: (C) = {'seis', '$', 'tres', 'cinco'}
Siguientes: (S) = {'$', 'tres'}

Conjuntode predicciones
Predicciones: (S -> B uno               ) = {'cuatro', 'uno', 'tres', 'dos', 'cinco'}
Predicciones: (S -> dos C               ) = {'dos'}
Predicciones: (S -> vacio               ) = {'$', 'tres'}
Predicciones: (A -> S tres B C          ) = {'cuatro', 'uno', 'tres', 'dos', 'cinco'}
Predicciones: (A -> cuatro              ) = {'cuatro'}
Predicciones: (A -> vacio               ) = {'cinco'}
Predicciones: (B -> A cinco C seis      ) = {'cuatro', 'uno', 'tres', 'dos', 'cinco'}
Predicciones: (B -> vacio               ) = {'uno', '$', 'seis', 'tres', 'siete', 'cinco'}
Predicciones: (C -> siete B             ) = {'siete'}
Predicciones: (C -> vacio               ) = {'seis', '$', 'tres', 'cinco'}

 Es una gramatica LL1?
La gramática No es LL(1).
Conflictos encontrados:
- En S:
    S -> B uno
    S -> dos C
  Interseccion = {'dos'}
- En S:
    S -> B uno
    S -> vacio
  Interseccion = {'tres'}
- En A:
    A -> S tres B C
    A -> cuatro
  Interseccion = {'cuatro'}
- En A:
    A -> S tres B C
    A -> vacio
  Interseccion = {'cinco'}
- En B:
    B -> A cinco C seis
    B -> vacio
  Interseccion = {'uno', 'tres', 'cinco'}

 Prueba de ASDR con un parser
Entrada: ['dos', 'tres', '$']
Resultado: Cadena ACEPTADA
```

---

## Ejercicio 3

Para el tercer ejercicio tenemos esta gramatica:

- S → A B C  
- S → S uno  
- A → dos B C  
- A → ε  
- B → C tres  
- B → ε  
- C → cuatro B  
- C → ε  

El primer paso del ejercicio es eliminar la recursividad por la izquierda de esta gramatica.   

La recursividad por la izquierda aparece en el no terminal S, porque existe la producción:

- S → S uno

Es decir, **S** tiene la forma típica:

- S → S a | b

donde:
- a = `uno`
- b = `A B C`

El primer paso sera crear un nuevo no terminal auxiliar, lo llamaremos **Sp**.   

Luego podemos reescribir las producciones de S
La regla estándar para eliminar recursividad por la izquierda es:

- S → b Sp  
- Sp → a Sp | ε  

Sustituyendo a y b:

- S → A B C Sp  
- Sp → uno Sp | ε  

### Gramática final usada en el programa (sin recursividad izquierda en S)

- S → A B C Sp  
- Sp → uno Sp  
- Sp → ε  
- A → dos B C  
- A → ε  
- B → C tres  
- B → ε  
- C → cuatro B  
- C → ε  

### Resultados de la ejecucion del codigo:

```text
=> Calculo de primeros/segundos/predicciones y Comprobacion LL1 

 Conjunto de primeros
Primeros: (A) = {'dos', 'vacio'}
Primeros: (B) = {'cuatro', 'vacio', 'tres'}
Primeros: (C) = {'cuatro', 'vacio'}
Primeros: (S) = {'dos', 'tres', 'cuatro', 'uno', 'vacio'}
Primeros: (Sp) = {'uno', 'vacio'}

Conjunto de siguientes
Siguientes: (A) = {'cuatro', 'uno', '$', 'tres'}
Siguientes: (B) = {'cuatro', 'uno', '$', 'tres'}
Siguientes: (C) = {'cuatro', 'uno', '$', 'tres'}
Siguientes: (S) = {'$'}
Siguientes: (Sp) = {'$'}

Conjuntode predicciones
Predicciones: (S -> A B C Sp            ) = {'cuatro', 'uno', '$', 'dos', 'tres'}
Predicciones: (Sp -> uno Sp             ) = {'uno'}
Predicciones: (Sp -> vacio              ) = {'$'}
Predicciones: (A -> dos B C             ) = {'dos'}
Predicciones: (A -> vacio               ) = {'cuatro', 'uno', 'tres', '$'}
Predicciones: (B -> C tres              ) = {'cuatro', 'tres'}
Predicciones: (B -> vacio               ) = {'cuatro', 'uno', 'tres', '$'}
Predicciones: (C -> cuatro B            ) = {'cuatro'}
Predicciones: (C -> vacio               ) = {'cuatro', 'uno', 'tres', '$'}

 Es una gramatica LL1?
La gramática No es LL(1).
Conflictos encontrados:
- En B:
    B -> C tres
    B -> vacio
  Interseccion = {'cuatro', 'tres'}
- En C:
    C -> cuatro B
    C -> vacio
  Interseccion = {'cuatro'}
  
 Prueba de ASDR con un parser
Entrada: ['dos', 'tres', '$']
Resultado: Cadena ACEPTADA
```







