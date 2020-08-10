 Para poder vincular la API del servidor de manera insegura, usando HTTP en vez de HTTPS, debe de comentarse la primer línea que se muestra debajo en el archivo environment.ts y proceder a comentar la segunda. El puerto 4000 es el que NodeJS utiliza para correr bajo HTTP y el 443 es el que utiliza para correr bajo HTTPS.

`  apiUrl: 'http://localhost:4000',`

  `apiUrl: 'https://localhost:443'`


Existen dos pares de certificados para correr el servidor y el cliente localmente. El del servidor se encuentra en el directorio _server/_certificates_, mientras que el del cliente se encuentra en la carpeta _src/assets/certificates_

Para instalar los certificados y que Windows los tome como válidos, seguir la siguiente referencia. Los certificados ya están generados, por lo cual para instalarlos directamente debe pasarse a la sección "_Trusting the certificate on Windows_".

Link: https://medium.com/@richardr39/using-angular-cli-to-serve-over-https-locally-70dab07417c8