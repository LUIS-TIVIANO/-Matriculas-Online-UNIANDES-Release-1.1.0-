# Caso práctico: Matrículas Online UNIANDES – Release 1.1.0

## 1. Identificación de Ítems de Configuración (IC) y Responsables

| Ítem de Configuración (IC) | Tipo | Responsable |
| :------------------------- | :--- | :---------- |
| Módulo de Pagos (código) | Código | Equipo de Desarrollo |
| Manual del Estudiante (documentación) | Docs | Equipo de Documentación |
| Script de Migración de Base de Datos (payments) | Scripts | Equipo de Bases de Datos |
| Módulo de Cálculo de Aranceles (código) | Código | Equipo de Desarrollo |




## 2. Registro de Estados (Status Accounting)

| Ítem de Configuración (IC) | Estado Actual | Fecha | Versión Asociada | Referencia |
| :------------------------- | :------------ | :---- | :--------------- | :--------- |
| Módulo de Pagos (código) | En desarrollo | 04/09/2025 | v1.1.0 | PR #123 (feature/pagos) |
| Manual del Estudiante (documentación) | En desarrollo | 04/09/2025 | v1.1.0 | DOC-2025-09-04-002 |
| Script de Migración de Base de Datos (payments) | En desarrollo | 04/09/2025 | v1.1.0 | Commit: abcdef123 (feature/pagos) |
| Módulo de Cálculo de Aranceles (código) | En desarrollo | 04/09/2025 | v1.1.0 | Bug #154 (hotfix/bug-154) |




## 3. Política de Versionado (SemVer)

Se adopta la política de Versionado Semántico (SemVer) Mayor.Menor.Parche (MAJOR.MINOR.PATCH).

**Justificación para v1.1.0:**

*   **MINOR (1):** Se incrementa el número menor porque se ha añadido una nueva funcionalidad (pago con tarjeta y wallet) que es compatible con versiones anteriores. Esta mejora introduce nuevas capacidades sin romper la compatibilidad con la API existente.
*   **PATCH (0):** Se mantiene en cero porque no hay correcciones de errores que no sean compatibles con versiones anteriores o que requieran un incremento mayor o menor.

**Uso de v1.1.1 (Hotfix):**

Se usaría la versión `v1.1.1` en caso de un **hotfix**, es decir, una corrección urgente de un error crítico en producción que no puede esperar a la próxima versión menor o mayor. Por ejemplo, si después del lanzamiento de `v1.1.0` se descubre un error grave que impide a los usuarios realizar pagos, se lanzaría `v1.1.1` para corregir específicamente ese problema, manteniendo la compatibilidad con la versión `v1.1.0`.




## 4. Estrategia de Ramas

Se propone una estrategia de ramas basada en Gitflow simplificado, utilizando las siguientes ramas:

*   `main`: Rama principal que siempre refleja el código listo para producción.
*   `release/1.1`: Rama de preparación para el lanzamiento de la versión 1.1.0. Aquí se consolidan las nuevas funcionalidades y correcciones de errores antes del lanzamiento.
*   `feature/pagos`: Rama de desarrollo para la nueva funcionalidad de pago con tarjeta y wallet.
*   `hotfix/bug-154`: Rama para la corrección urgente del bug #154 en el cálculo de aranceles.

```mermaid
graph TD
    A[main] --> B{release/1.1}
    B --> C[feature/pagos]
    B --> D[hotfix/bug-154]
    C --> B
    D --> B
    B --> A
```





## 5. Plan de Etiquetas (Tags)

Se utilizarán tags anotados para marcar los puntos clave del lanzamiento, siguiendo la convención SemVer.

*   **`v1.1.0-rc1` (Release Candidate 1):** Se creará este tag cuando la rama `release/1.1` esté lista para las pruebas de UAT (User Acceptance Testing). Representa una versión casi final, que se espera que sea la versión de lanzamiento a menos que se encuentren errores críticos.
    ```bash
    git tag -a v1.1.0-rc1 -m "Release Candidate 1 para Matrículas Online v1.1.0. Incluye pago con tarjeta/wallet y corrección bug #154."
    ```

*   **`v1.1.0` (Release Final):** Se creará este tag una vez que la versión `v1.1.0-rc1` haya pasado exitosamente las pruebas de UAT y esté aprobada para producción. Este tag marcará la versión oficial de lanzamiento.
    ```bash
    git tag -a v1.1.0 -m "Lanzamiento oficial de Matrículas Online v1.1.0. Nueva función de pagos y corrección de aranceles."
    ```

*   **Anticipación `v1.1.1` (Hotfix):** Si después del lanzamiento de `v1.1.0` se detecta un error crítico en producción que requiere una corrección inmediata, se crearía una rama `hotfix/` desde `main` (o desde el tag `v1.1.0`), se aplicaría la corrección y, una vez probada, se etiquetaría como `v1.1.1`.
    ```bash
    git tag -a v1.1.1 -m "Hotfix para Matrículas Online v1.1.1. Corrección urgente de [descripción del bug]."
    ```




## 6. Nota de Versión (CHANGELOG) para v1.1.0

**Matrículas Online UNIANDES - Versión 1.1.0**

Esta versión introduce mejoras significativas en la funcionalidad de pagos y corrige un error crítico en el cálculo de aranceles. Se recomienda a todos los usuarios revisar la sección de pagos del manual del estudiante actualizado.

**Novedades:**
*   Implementación de la nueva función de pago con tarjeta y wallet, ofreciendo más opciones y flexibilidad a los estudiantes.

**Correcciones:**
*   Solucionado el bug #154 que afectaba el cálculo de aranceles, asegurando la precisión en los montos a pagar.

**Riesgos Conocidos:**
*   Posible impacto en la integración con sistemas de pago externos si no se han actualizado los certificados o credenciales. Se recomienda verificar la conectividad.

**Verificación Básica:**
*   Confirmar que los pagos con tarjeta y wallet se procesan correctamente y se reflejan en el sistema.
*   Verificar que el cálculo de aranceles es preciso para diferentes escenarios de matrícula.
*   Asegurar que el manual del estudiante muestra la información actualizada de pagos.




## 7. Línea Base UAT y Criterios de Aprobación a Producción

**Ítems de Configuración en la Línea Base UAT:**

La línea base para las pruebas de Aceptación de Usuario (UAT) para la versión `v1.1.0-rc1` incluirá los siguientes ítems de configuración:

*   **Módulo de Pagos (código):** Con la nueva funcionalidad de pago con tarjeta y wallet.
*   **Manual del Estudiante (documentación):** Con la sección de pagos actualizada.
*   **Script de Migración de Base de Datos (payments):** Para la tabla `payments`.
*   **Módulo de Cálculo de Aranceles (código):** Con la corrección del bug #154.

**Criterios de Aprobación para el Pase a Producción:**

Para que la versión `v1.1.0` sea aprobada para su despliegue en producción, se deben cumplir los siguientes criterios:

1.  **Pruebas de UAT Exitosas:** Todas las pruebas de aceptación de usuario deben haber sido ejecutadas y aprobadas por el área académica y los usuarios clave, sin la detección de defectos críticos o mayores.
2.  **Rendimiento y Estabilidad:** Las pruebas de rendimiento y estabilidad deben demostrar que el sistema puede manejar la carga esperada y que no presenta degradación en el servicio.
3.  **Seguridad:** Se deben haber realizado pruebas de seguridad y cualquier vulnerabilidad identificada debe haber sido mitigada o aceptada con un riesgo bajo.
4.  **Documentación Actualizada:** Toda la documentación relevante (manuales de usuario, guías de instalación, etc.) debe estar actualizada y aprobada.
5.  **Revisión de Código:** El código de los ítems de configuración debe haber pasado por una revisión de pares y cumplir con los estándares de calidad definidos.
6.  **Aprobación Formal:** Se debe contar con la aprobación formal del Product Owner y de los stakeholders clave para el pase a producción.


