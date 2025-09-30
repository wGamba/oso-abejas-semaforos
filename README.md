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

---

## Mecanismo de finalización

- Se usa una **bandera entera `terminado`** para indicar cuando el oso ya completó todos sus ciclos.  
- Al finalizar, el oso:  
  - Cambia `terminado = 1`.  
  - Libera `semVacio` tantas veces como abejas (`NABEJAS`) para que ninguna quede bloqueada.  
- Cada abeja:  
  - Antes de producir, revisa si `terminado == 1`.  
  - Si es así, devuelve el semáforo y termina su ejecución ordenadamente.  

De este modo, se evita que queden hilos bloqueados al terminar la simulación.

---

## Flujo del Programa

- **Abejas**  
  1. Esperan a que haya espacio (`wait(semVacio)`).  
  2. Verifican si el oso terminó (`terminado == 1`). Si sí, devuelven y salen.  
  3. Entran en la sección crítica (`wait(semTarro)` y `wait(semProduccion)`).  
  4. Añaden una porción al tarro.  
  5. Si el tarro llega a `M`, despiertan al oso (`signal(semOso)`).  
  6. Salen de la sección crítica (`signal(semProduccion)` y `signal(semTarro)`).  

- **Oso**  
  1. Permanece dormido hasta que `semOso` lo despierte.  
  2. Accede al tarro (`wait(semTarro)`).  
  3. Se come toda la miel y lo vacía.  
  4. Vuelve a liberar los espacios (`signal(semVacio)` `M` veces).  
  5. Se duerme nuevamente hasta el siguiente llenado.  
  6. Cuando completa sus `CICLOS`:  
     - Marca `terminado = 1`.  
     - Libera `semVacio` para desbloquear a las abejas pendientes.  

---

## Cómo se solucionó el deadlock de las abejas

- **Problema original**: al terminar los ciclos, el oso ya no liberaba `semVacio`.  
- Las abejas seguían ejecutando en un ciclo infinito y quedaban bloqueadas en `wait(semVacio)` → **deadlock**.  

- **Solución implementada**:  
  - Se agregó la **bandera `terminado`**.  
  - El oso, al terminar, cambia la bandera y libera `semVacio` para que las abejas pendientes se desbloqueen.  
  - Cada abeja revisa `terminado` y, si es 1, finaliza su ejecución.  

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
  - Al finalizar los ciclos, se evita el deadlock mediante la bandera `terminado` y la liberación de `semVacio`.  
