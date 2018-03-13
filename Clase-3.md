## Clase 3
12 de Marzo de 2018.

### Entendiendo los Pixeles

Para que nuestro HTML ocupe todo nuestro *canvas* necesitamos las siguientes etiquetas de html dentro de *<head>*:

```
  <style>
    body {
      padding: 0;
      margin: 0;
    }
    
    canvas {
      position: fixed;
      top: 0;
      left: 0;
      z-index: 1;
    }
    
    #content {
      position: relative;
      z-index: 2;
    }
    
    html {
      overflow: hidden;
    }
  </style>

  <meta name="viewport" content="user-scalable=no,initial-scale=1,maximum-scale=1,minimum-scale=1,width=device-width">

```
