# Control de producción de una fábrica

**Asignatura:** UCOM250 - Organización y Arquitectura de Datos  
**Integrantes:** MARCOS LOPEZ 
**Año:** 2026  
**Fecha:** 19/11/2026

---

## Descripción

### Escenario

Una fábrica de componentes electrónicos requiere un programa que procese información de su producción diaria. El sistema registra inicialmente 24 unidades fabricadas y 40 unidades correspondientes a un segundo registro de producción. A partir de estos datos, se realizan operaciones de suma y resta para obtener valores intermedios relacionados con cantidades acumuladas y diferencias de producción. Algunas instrucciones utilizan resultados generados anteriormente, mientras otras modifican registros que ya han sido consultados.

Después de realizar las operaciones, el sistema verifica el resultado de una suma para establecer el estado del procesamiento. Si el valor calculado es distinto de cero, se almacena el código 303, que identifica un proceso de producción registrado; si el resultado es cero, se almacena cero. El programa utiliza una posición específica de memoria para conservar este estado y permitir su posterior consulta.

---
## Objetivo

Implementar en ensamblador MIPS un programa que procese dos registros diarios de producción (24 y 40 unidades) mediante operaciones de suma y resta, evalúe el resultado final en `$t0` y almacene en memoria el código de estado `303` (si es distinto de cero) o `0` (si es cero) en la variable `estado`.

---
## Uso

1. Abrir `proyecto03.s` en el simulador **mipsy web** con el botón **Load**.
2. Presionar **Run**.
3. Verificar el resultado:
   - En `used registers`, `$t1` debe tener el valor `303`.
   - En la pestaña `data`, la dirección `0x10010030` (variable `estado`) debe mostrar `2f 01 00 00`, que es `303` en hexadecimal.
---
## Ejemplo de ejecución

Al ejecutar `proyecto03.s` con `produccion = 24` (`0x10010000`) y `registro = 40` (`0x10010018`):

- **Registros principales al finalizar:** `$t0 = 96`, `$t1 = 303`, `$t2 = 10`, `$t3 = 48`, `$t4 = 24`, `$t5 = 72`, `$t6 = 38`, `$t7 = 72`, `$t8 = 24`, `$t9 = 40`, `$v0 = 10`.
- **Memoria de datos (`0x10010030`):** `2f 01 00 00` (`0x0000012F` = `303` en decimal).
- **Salida del simulador:** `Program exited with exit status 0`.
---
### Referencias utilizadas

1. Citas APA - Normas APA. (s.f.). *Citas APA - Normas APA*. https://normas-apa.org/citas/

2. CiteMaker. (s.f.). *CiteMaker Cite Web | APA 7th Edn.*. https://chromewebstore.google.com/detail/citemaker-citeweb-apa-7th/naankklphfojljboaokgfbheobbgenka

3. Harris, D. M., & Harris, S. L. (2013). Digital design and computer architecture (2nd ed.). Morgan Kaufmann.
   
4. Missouri State University. (s. f.). MARS (MIPS Assembler and Runtime Simulator). https://computerscience.missouristate.edu/mars-mips-simulator.htm
   
5. Patterson, D. A., & Hennessy, J. L. (2021). Computer organization and design MIPS edition: The hardware/software interface (6th ed.). Morgan Kaufmann.
