# Casos de prueba – clase Integer (EPD-4, Problema 1)

Issue relacionado: #6  ·  Milestone: EPD-4  ·  Rama: `test-integer`
Clase de test: `EPD-4/P1/src/test/java/es/upo/cal/IntegerTest.java` (TestNG)

| ID | Método probado | Pasos | Resultado esperado |
|----|----------------|-------|--------------------|
| TC-INT-01 | `parseInt` | Llamar a `Integer.parseInt("123")` | Devuelve `123` |
| TC-INT-02 | `parseInt` | Llamar a `Integer.parseInt("-45")` | Devuelve `-45` |
| TC-INT-03 | `parseInt` | Llamar a `Integer.parseInt("hola")` | Lanza `NumberFormatException` |
| TC-INT-04 | `parseInt` | Llamar a `Integer.parseInt("2147483648")` (uno más que el máximo) | Lanza `NumberFormatException` |
| TC-INT-05 | `valueOf` | Llamar a `Integer.valueOf(7)` y pedir `intValue()` | Devuelve `7` |
| TC-INT-06 | `compare` | Comparar (3,5), (5,5) y (9,5) | Negativo, `0` y positivo respectivamente |
| TC-INT-07 | `max` / `min` | Llamar a `Integer.max(4,10)` y `Integer.min(4,10)` | `10` y `4` |
| TC-INT-08 | `sum` | Llamar a `Integer.sum(2,3)` | Devuelve `5` |
| TC-INT-09 | `MAX_VALUE` | Calcular `Integer.MAX_VALUE + 1` | Es igual a `Integer.MIN_VALUE` (desbordamiento) |
| TC-INT-10 | `toBinaryString` | Llamar a `Integer.toBinaryString(10)` | Devuelve `"1010"` |
| TC-INT-11 | `equals` | Comparar `Integer.valueOf(100)` con `100` y con `100L` | `true` con `100`; `false` con `100L` (es un Long) |
