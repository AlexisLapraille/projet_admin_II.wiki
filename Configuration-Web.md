# Installation

1. Construire l'image à l'aide d'un Dockerfile. 
`docker build -t ...`
2. Taguer l'image
`docker tag ...`
3. Push sur le Dockerhub.
`docker push ....`
4. Pull l'image sur le VPS.
`docker pull ...`
5. Lancer l'image.
`docker run -t -d -p 80:80 [id] `

* creation d'un virtualhost

# Troubleshooting

Pour accéder au log, il suffit de taper : `docker exec -it [id] bash -l` 
* systemctl status apache =  si le serveur est running
* 

