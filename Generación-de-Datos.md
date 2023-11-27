# Estrategia

Para la generación aleatoria de datos se tomo un acercamiento caso-a-caso, pero la idea general se ve así.

- 20 escenarios funcionales positivos base. La idea detrás de esto es usar datos positivos para llenar los formularios o facilitar la navegación de la página.
- 20 escenarios funcionales negativos base. La idea detrás de esto es usar datos negativos, aquellos mas propensos a dañar la aplicación, para llenar los formularios o facilitar la navegación de la página.

Total: 40

Para cada uno de los escenarios funcionales, se van a usar las tres estrategias de generación de datos: `apriori`, `dinámica`, `aleatoria`. La implementación de cada una se ve en los ejemplos de cada escenario, pues usamos estrategias distintas para cada uno.

Total: 120 = 40 escenarios * 3 estrategias de prueba.

## Detalle

### Escenarios de Páginas

1. Crear Página Positivo
2. Crear Página Negativo
3. Editar Página Positivo
4. Editar Página Negativo
5. Publicar Página Positivo
6. Publicar Página Negativo
7. Programar Página Positivo
8. Programar Página Negativo
9. Desprogramar Página Positivo
10. Desprogramar Página Negativo

10 * 3 = 30 Escenarios

La implementación de esta funcionalidad la puedes [encontrar acá](https://github.com/AfLosada/Ghost_MISO/tree/main/pruebas-aleatorias/pages)

### Escenarios de Tags

1. Crear Tag Positivo
2. Crear Tag Negativo
3. Crear internal tag Positivo
4. Crear internal tag Negativo
5. Eliminar tag Positivo
6. Eliminar tag Negativo
7. Editar tag Positivo
8. Editar tag Negativo
9. Validar color Positivo
10. Validar color negativo Negativo

10 * 3 = 30 Escenarios

