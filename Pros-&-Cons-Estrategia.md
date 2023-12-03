# End to End

Herramienta | Pros | Cons
----------- | ---- | ----
Playwright  | <ul><li>API similar a Jest</li><li>Buena herramienta para grabar pruebas</li><li>Facil revisar los resultados de las pruebas</li><li>Orientado a pruebas</li><li>Se puede automatizar el signup y el login</li></ul> | <ul><li>Los selectores automáticos son `flaky`, pues aveces usan el camino fácil y este no se mantiene en todas las pruebas necesariamente</li><li>Hay una curva de aprendizaje, especialmente para el login y el signup</li> <li>Puesto que tiene tantas herramientas para facilitar la escritura de las pruebas, las mismas tienden a separarse de los page objects y el patrón Given -> When -> Then</li></ul>
Kraken| <ul><li>Permite comunicación entre escenarios</li><li>Permite la ejecución de pruebas en paralelo</li><li>Se tiene acceso a todo el driver del navegador, permitiendo hacer varias cosas para encontrar componentes de HTML.</li><li>El lenguaje que se utiliza para desarrollar las pruebas es fácil de entender para desarrolladores y personas del negocio</li><li>Es flexible en cuanto a los niveles de detalle que le permite al desarrollador probar en cada escenario</li></ul> | <ul><li>Alta curva de aprendizaje, pues está pensado en otro lenguaje y tiene una manera de hacer pruebas distinta</li><li>Carece de abstracciones que facilitan el desarrollo de las pruebas</li><li>Carece de grabado automático de eventos en la pantalla. Esto implíca un alto requerimiento de conocimiento sobre la API del navegador</li><li>Fomenta las buenas prácticas de programación de pruebas para el cliente, pues uno sigue el Client -> When -> Then y los Page Objects </li></ul>
Cypress | <ul><li>Documentación amplia</li><li>Interfaz de usuario amigable.</li><li>Ejecucion rapida.</li><li>Es facil identificar los elementos que se quieres interactuar y programar la forma de como interactuar con estos elementos, ejempo los tipo input.</li></ul> </li><li> Se puede ver las funcionalidades en la interfaz del navegador.</li></ul>| <ul><li>No se puede navegar entre dominios</li><li>Para un mejor funcionamiento se requiere acceso al codigo fuente</li><li>Para sacrale buen provecho requiere conocimiento de javascript</li><li>Es más difícil el seleccionar un elemento que no posee un id estable, muchos ids de los elementos cambian sus numeros en cada aprtura de la aplicación por lo que seleccionarlos para poder usarlos es más difícil.</li><li>Es lenta ya que siempre se espera a que los componentes esten cargados</li></ul>

# VRT 

## Pros y contras de BackstopJS


Pros | Contras
-- | --
Se puede integrar con herramientas de automatización de pruebas | Configuración inicial de más bajo nivel (más compleja)
Detecta errores de superposición de elementos | Costosa en cuanto a tiempo, sobretodo si se hace en más de un navegador / plataforma
Permite configurar muchos aspectos de las pruebas de regresión visual | Dependencia de librerías de terceros para lost test automatizados
Contempla tanto escenarios como generación de reporte, lo cual la hace mas integral | Solo permite automatizar Chrome como navegador
Configuración super simple, permite generar un reporte de manera automática y no requiere escribir código JS | Unicamente está integrada con Puppeteer, lo cual restringe el uso de otras herramientas automatizadoras
 | La simplicidad inicial es engañosa pues se puede expandir la herramienta, pero esto si require una curva de aprendizaje mayor


## Pros y contras de ResembleJS

Pros | Contras
-- | --
Permite conocer la diferencia entre dos imágenes mediante un script | No ofrece herramientas para generar reportes o automatizacion de pruebas
Permite evaluar la diferencia de imágenes a medida que se toman pantallazos en los tests | Alto consumo de recursos computacionales
Documentación clara y concisa, que facilita la implementación y uso | Fuerte dependencia de otras librerías
Brinda versatilidad para incorporar en cualquier herramienta de automatización | Resemble tiene dificultades para detectar cambios sutiles en las imágenes, especialmente si las imágenes son muy similares entre sí. Esto puede resultar en falsos negativos o falsos positivos.
Permite customizar los reportes acorde a las necesidades de la empresa con mayor facilidad | Al comparar capturas de pantalla, pueden haber cambios notables cuando una página ha modificado solo una imagen, incluso es posible que todos los componentes estén en su lugar. Esta situación puede dar lugar a falsos positivos, ya que la herramienta se basa en la comparación de colores.
Es bastante flexible en cuanto a los parámetros de color, browser, urls, ancho y alto de las interfaces que se deben probar | La flexibilidad puede ir en contra, si uno no quiere tener una Integracion tan alta con las herramientas de pruebas e2e. 
 
# Generacion de datos

## Mockaroo

Pros | Contras
-- | --
Facil configuración | Dependencia de una API externa
Multiples tipos de datos ya creados | Hay una cantidad finita de tipos de datos generados, para casos específicos no funciona tan bien. 
No se integra en el código, hay que leer un archivo CSV con los datos autogenerados | ----- 

## FakerJs


Pros | Contras
-- | --
Muy configurable. | No tiene tanta variedad de configuración prehechas que sean de utilidad (por ejemplo como los diferentes tipos de Mockaroo)
Se integra de manera directa en el código. Fácil de automatizar en la generación de escenarios| Se integra de manera directa en el código. Está acoplado a los datos que se usan y toca inventarse una estrategia para manejar la integración con varias apis de pruebas. 

