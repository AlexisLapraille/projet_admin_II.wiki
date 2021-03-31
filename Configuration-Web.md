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

* creation d'un virtualhost <br></br>


source: https://openclassrooms.com/fr/courses/857447-apprenez-le-fonctionnement-des-reseaux-tcp-ip/857445-le-service-web
# Troubleshooting

Pour accéder au log, il suffit de taper : `docker exec -it [id] bash -l` 
* systemctl status apache =  si le serveur est running
* journalctl = observer les logs
* apachectl = check les configuration d'apache


source : https://www.ibm.com/support/knowledgecenter/SS8JB4_19.x/com.ibm.wbpm.wle.editor.doc/topics/web_service_security_I_copy.html?origURL=SS8JB4_18.0.0/com.ibm.wbpm.wle.editor.doc/topics/web_service_security_I_copy.html
