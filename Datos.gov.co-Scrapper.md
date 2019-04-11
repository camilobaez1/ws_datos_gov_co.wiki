### Descripción

Esta práctica se ha realizado bajo el contexto de la asignatura Tipología y ciclo de vida de los datos, perteneciente al Máster en Ciencia de Datos de la Universitat Oberta de Catalunya. En ella, se aplican técnicas de web scraping mediante el lenguaje de programación Python para extraer así datos de la web www.datos.gov.co y generar un dataset.

### Miembros del equipo

La actividad ha sido realizada de manera individual por Camilo Octavio Baez Ramos.

### Ficheros del código fuente

_main.py:_ Scrapper programado para extraer la información del sitio web [www.datos.gov.co](www.datos.gov.co), requiere el driver chromedriver.exe el cual puede ser descargado desde el sitio web [http://chromedriver.chromium.org/](http://chromedriver.chromium.org/) dependiendo de su versión de Google Chrome, esto debido a que para poder extraer los datos generados por Ajax en el sitio se requiere utilizar la librería Selenium la cual necesita de este controlador para funcionar.

_open_data_colombia pag ##-###.csv:_ Datasets generados por el scrapper en paquetes de pagina ## hasta pagina ###.