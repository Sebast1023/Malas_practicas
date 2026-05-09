# Malas_practicas

Integrantes

- Yhoan Mauricio Bermudez Tique (20242020242)

- Sebastian David Trujillo Vargas (20242020217)

- David Felipe Batanero Molina (20241020092)

# Antipatrones de Software

## 1. God Object (Objeto Dios)

Un **God Object** es una clase que concentra demasiadas responsabilidades y controla gran parte de la lógica del sistema.

### Problemas

* Código difícil de mantener.
* Alto acoplamiento.
* Baja reutilización.
* Cambios pequeños afectan muchas partes.

### Ejemplo

```java
class Sistema {
    void gestionarUsuarios() {}
    void generarReportes() {}
    void procesarPagos() {}
    void enviarCorreos() {}
}
```

### Solución

Aplicar el principio de responsabilidad única (**SRP**) y dividir la lógica en varias clases.

---

# 2. Spaghetti Code (Código Espagueti)

Código desorganizado con flujo difícil de seguir y dependencias caóticas.

### Problemas

* Difícil de entender.
* Complicado de depurar.
* Mantenimiento costoso.

### Ejemplo

```python
if x:
    while y:
        if z:
            for i in range(10):
                if a:
                    ...
```

### Solución

Modularizar el código y mejorar la estructura lógica.

---

# 3. Copy-Paste Programming

Consiste en copiar y pegar código repetidamente en lugar de reutilizar componentes.

### Problemas

* Duplicación de errores.
* Mantenimiento complicado.
* Código innecesariamente largo.

### Ejemplo

```java
void calcularEmpleado1() {}
void calcularEmpleado2() {}
void calcularEmpleado3() {}
```

### Solución

Crear funciones reutilizables o clases genéricas.

---

# 4. Golden Hammer (Martillo Dorado)

Usar siempre la misma tecnología o patrón aunque no sea adecuado.

### Problemas

* Soluciones ineficientes.
* Complejidad innecesaria.
* Limitación tecnológica.

### Ejemplo

Usar una base de datos relacional para todo, incluso datos temporales simples.

### Solución

Elegir herramientas según el problema específico.

---

# 5. Lava Flow

Código viejo o inútil que permanece porque nadie quiere tocarlo.

### Problemas

* Incrementa complejidad.
* Confusión para nuevos desarrolladores.
* Riesgo de errores ocultos.

### Ejemplo

```java
// NO BORRAR, TAL VEZ SE USE
void metodoViejo() {}
```

### Solución

Eliminar código muerto y mantener documentación clara.

---

# 6. Boat Anchor (Ancla de Barco)

Componente pesado o inútil que ralentiza el proyecto.

### Problemas

* Reduce rendimiento.
* Aumenta dependencias innecesarias.
* Complica despliegues.

### Ejemplo

Incluir una librería enorme para usar una sola función pequeña.

### Solución

Usar dependencias ligeras y necesarias.

---

# 7. Reinventar la Rueda

Crear soluciones desde cero cuando ya existen herramientas confiables.

### Problemas

* Pérdida de tiempo.
* Más errores.
* Costos innecesarios.

### Ejemplo

Crear tu propio sistema de autenticación en lugar de usar uno probado.

### Solución

Evaluar bibliotecas y frameworks existentes antes de programar.

---

# 8. Hard Code (Valores Quemados)

Valores escritos directamente en el código fuente.

### Problemas

* Difícil configuración.
* Baja flexibilidad.
* Riesgo al modificar.

### Ejemplo

```python
conexion = "192.168.1.1"
```

### Solución

Usar archivos de configuración o variables de entorno.

---

# 9. Magic Numbers

Uso de números sin contexto ni explicación.

### Problemas

* Código poco legible.
* Difícil mantenimiento.

### Ejemplo

```java
if (temperatura > 37.5) {}
```

### Solución

Usar constantes descriptivas.

```java
final double TEMPERATURA_MAXIMA = 37.5;
```

---

# 10. Programming by Exception

Usar excepciones para controlar el flujo normal del programa.

### Problemas

* Código lento.
* Difícil de leer.
* Mal manejo de errores reales.

### Ejemplo

```python
try:
    valor = lista[10]
except:
    valor = None
```

### Solución

Validar condiciones antes de lanzar excepciones.

---

# 11. Cargo Cult Programming

Copiar código sin entender cómo funciona.

### Problemas

* Errores ocultos.
* Dependencias innecesarias.
* Baja calidad del software.

### Ejemplo

Copiar configuraciones de internet “porque funcionan”.

### Solución

Comprender el propósito del código antes de implementarlo.

---

# 12. Premature Optimization

Optimizar demasiado pronto sin necesidad real.

### Problemas

* Código complejo.
* Pérdida de tiempo.
* Difícil mantenimiento.

### Ejemplo

Usar algoritmos avanzados para un sistema pequeño.

### Solución

Primero hacer que funcione, luego medir y optimizar.

---

# 13. Swiss Army Knife (Navaja Suiza)

Clase o componente que intenta hacer demasiadas cosas.

### Problemas

* Baja cohesión.
* Complejidad excesiva.
* Difícil reutilización.

### Ejemplo

```java
class Utilidades {
    void imprimir() {}
    void conectarBD() {}
    void calcularNomina() {}
}
```

### Solución

Separar funcionalidades por responsabilidad.

---

# 14. Singleton Abuse

Uso excesivo del patrón Singleton.

### Problemas

* Dependencias ocultas.
* Difícil testing.
* Problemas de concurrencia.

### Ejemplo

```java
Config.getInstance()
```

### Solución

Usar inyección de dependencias cuando sea posible.

---

# 15. Yo-Yo Problem

Jerarquías de herencia tan profundas que obligan a subir y bajar muchas clases para entender el sistema.

### Problemas

* Difícil comprensión.
* Mantenimiento complejo.
* Acoplamiento excesivo.

### Ejemplo

```text
Animal -> Mamifero -> Canino -> Perro -> PastorAleman
```

### Solución

Preferir composición sobre herencia excesiva.
