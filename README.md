# Problema del Oso y las Abejas

## Consigna
Se tienen **n abejas** y un **hambriento oso**. Comparten un tarro de miel.  
- Inicialmente el tarro de miel está vacío.  
- Su capacidad es **M porciones de miel**.  
- El oso duerme hasta que el tarro de miel se llene.  
- Cuando el tarro está lleno, el oso se despierta, **se come toda la miel** y vuelve a dormir.  
- Cada abeja produce una porción de miel que coloca en el tarro.  
- La abeja que llena el tarro de miel despierta al oso.  

El objetivo es **sincronizar** a las abejas y al oso para evitar inconsistencias en el acceso al tarro.

---

## Solución con Semáforos

El programa utiliza **únicamente semáforos**, no monitores.

### Semáforos empleados

1. **`semTarro`**
   - Exclusión mutua sobre el recurso compartido `miel`.
   - Garantiza que solo un proceso (abeja u oso) pueda modificar el tarro a la vez.

2. **`semVacio`**
   - Representa el espacio libre en el tarro.  
   - Inicializado en `tamTarro`.  
   - Cada abeja que produce hace `wait(semVacio)` → reduce el espacio disponible.  
   - Cuando el oso come, libera de nuevo los `tamTarro` espacios con `signal(semVacio)`.

3. **`semOso`**
   - Controla el sueño del oso.  
   - Inicializado en 0.  
   - Solo la abeja que pone la última porción de miel (llenando el tarro) hace `signal(semOso)` → despierta al oso.

4. **`semProduccion`**
   - Garantiza que las abejas entren de una en una a la **sección crítica de producción**.  
   - Evita condiciones de carrera cuando varias abejas intentan poner miel casi al mismo tiempo.  

5. **`semFin` (nuevo)**
   - Señal que indica a las abejas que el oso **terminó sus ciclos**.  
   - Usado para evitar que las abejas queden bloqueadas esperando `semVacio` cuando ya no habrá más liberaciones.  

---

## Flujo del Programa

- **Abejas**  
  1. Esperan a que haya espacio (`wait(semVacio)`).  
  2. Entran en la sección crítica (`wait(semTarro)` y `wait(semProduccion)`).  
  3. Añaden una porción al tarro.  
  4. Si el tarro llega a `M`, despiertan al oso (`signal(semOso)`).  
  5. Salen de la sección crítica (`signal(semProduccion)` y `signal(semTarro)`).  
  6. Si reciben la señal de `semFin`, **terminan su ejecución ordenadamente**.  

- **Oso**  
  1. Permanece dormido hasta que `semOso` lo despierte.  
  2. Accede al tarro (`wait(semTarro)`).  
  3. Se come toda la miel y lo vacía.  
  4. Vuelve a liberar los espacios (`signal(semVacio)` `M` veces).  
  5. Se duerme nuevamente hasta el siguiente llenado.  
  6. Cuando completa sus `CICLOS`, emite la señal `semFin` para que las abejas terminen.  

---

## Cómo se solucionó el deadlock de las abejas

- **Problema original**: al terminar los ciclos, el oso ya no liberaba `semVacio`.  
- Las abejas seguían ejecutando en un ciclo infinito y quedaban bloqueadas en `wait(semVacio)` → **deadlock**.  

- **Solución implementada**:  
  - Se agregó el semáforo `semFin`.  
  - El oso lo activa al finalizar todos sus ciclos.  
  - Cada abeja verifica este semáforo antes de intentar producir.  
  - Si detectan la señal, **salen del ciclo infinito** y finalizan correctamente.  

De este modo, el programa termina de forma **ordenada**, sin procesos bloqueados.  

---

## Conclusión

- Esta solución **usa únicamente semáforos** para la sincronización.  
- No hay **monitores** ni variables de condición en el código.  
- La lógica garantiza:  
  - Exclusión mutua en el acceso al tarro.  
  - El oso solo se despierta cuando el tarro está lleno.  
  - Las abejas esperan si el tarro está lleno.  
  - No se producen condiciones de carrera ni inconsistencias en el conteo de miel.  
  - Al finalizar los ciclos, se evita el deadlock mediante `semFin`.
