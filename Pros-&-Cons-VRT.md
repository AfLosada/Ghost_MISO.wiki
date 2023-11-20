# Pros y contras de BackstopJS


Pros | Contras
-- | --
Se puede integrar con herramientas de automatización de pruebas | Configuración inicial de más bajo nivel (más compleja)
Detecta errores de superposición de elementos | Costosa en cuanto a tiempo, sobretodo si se hace en más de un navegador / plataforma
Permite configurar muchos aspectos de las pruebas de regresión visual | Dependencia de librerías de terceros para lost test automatizados
Contempla tanto escenarios como generación de reporte, lo cual la hace mas integral | Solo permite automatizar Chrome como navegador
Configuración super simple, permite generar un reporte de manera automática y no requiere escribir código JS | Unicamente está integrada con Puppeteer, lo cual restringe el uso de otras herramientas automatizadoras
 | La simplicidad inicial es engañosa pues se puede expandir la herramienta, pero esto si require una curva de aprendizaje mayor



# Pros y contras de ResembleJS

Pros | Contras
-- | --
Permite conocer la diferencia entre dos imágenes mediante un script | No ofrece herramientas para generar reportes o automatizacion de pruebas
Permite evaluar la diferencia de imágenes a medida que se toman pantallazos en los tests | Alto consumo de recursos computacionales
Documentación clara y concisa, que facilita la implementación y uso | Fuerte dependencia de otras librerías
Brinda versatilidad para incorporar en cualquier herramienta de automatización | Resemble tiene dificultades para detectar cambios sutiles en las imágenes, especialmente si las imágenes son muy similares entre sí. Esto puede resultar en falsos negativos o falsos positivos.
Permite customizar los reportes acorde a las necesidades de la empresa con mayor facilidad | Al comparar capturas de pantalla, pueden haber cambios notables cuando una página ha modificado solo una imagen, incluso es posible que todos los componentes estén en su lugar. Esta situación puede dar lugar a falsos positivos, ya que la herramienta se basa en la comparación de colores.
Es bastante flexible en cuanto a los parámetros de color, browser, urls, ancho y alto de las interfaces que se deben probar | La flexibilidad puede ir en contra, si uno no quiere tener una Integracion tan alta con las herramientas de pruebas e2e. 
 


 






