# despr2_3

1. Para realizar esta práctica, tienes dos opciones:
Usar Docker desde el host directamente (recomendado para Linux/WSL). En este caso, pasa
directamente al paso 2. Si quieres saber cómo instalar Docker, revisa la sección UD2.10.
Usar Docker desde una máquina virtual (recomendado para realizar en el aula). En dicho caso,
crea una VM con Ubuntu Server e instala Docker:


*Aqui se me olvido sacar capturas

   Después de añadirte al grupo docker, cierra sesión y vuelve a entrar para que los cambios tengan
   efecto.
   Indica cómo has creado la VM a partir de la máquina base limpia, así como la reasignación de
   puertos si es necesario. Piensa que las peticiones HTTP que hagas desde el host (navegador)
   deben llegar al contenedor Docker dentro de la VM. Por tanto, si antes redirigías el puerto 8080
   del host al puerto 80 de la VM, ahora debes redirigir el puerto 8080 del host al puerto 8083 de la
   VM (donde estará Apache).

2. Levantar Apache y Nginx con Docker mediante el comando docker run y con el bind mount al sitio web

   Sitio Apache:

   *Aqui se me olvido sacar captura

  Sitio Nginx: además del bind mount al sitio, necesitamos un server block personalizado. Crea el
  archivo nginx/default.conf con el siguiente contenido:

   ![Captura 1](https://github.com/braiscastro/despr2_3_docker/blob/main/img/Captura%201.png)


3. Verificar
  Contenedores en ejecución:

  Sitio Apache:
    Abre http://localhost:8083
    Comprueba navegación, imágenes y estilos
    Logs (opcional): docker logs -f apache-a23
  
  ![Captura 3](https://github.com/braiscastro/despr2_3_docker/blob/main/img/Captura%203.png)
  
  Sitio Nginx:
    Abre http://localhost:8084
    Comprueba navegación, imágenes y estilos
    Logs (opcional): docker logs -f nginx-a24

  ![Captura 4](https://github.com/braiscastro/despr2_3_docker/blob/main/img/Captura%204.png) 


4. Alternativamente, usar Docker Compose. Vamos a añadir Healthcheck y restart policy, es decir,
asegurarnos de que los contenedores se reinicien automáticamente si fallan y de que se realicen
comprobaciones de salud.
Crea docker-compose.yml:

*Aqui se me olvidaron la gran mayoria de las capturas


![Captura 5](https://github.com/braiscastro/despr2_3_docker/blob/main/img/Captura%201.png)

