#node --> please run everything on my pipiline
#creating docker pod and running agent pod inside of it

template = '''
apiVersion: v1
kind: Pod
metadata:
  labels:
    run: docker
  name: docker
spec:
  containers:
  - command:
    - sleep
    - "3600"
    image: docker
    name: docker
    volumeMounts:
    - mountPath: /var/run/docker.sock
      name: docker
  volumes:
  - name: docker
    hostPath:        
      path: /var/run/docker.sock
    '''

podTemplate(cloud: 'kubernetes', label: 'docker', name: 'docker', yaml: template) {
    node("docker") {             #-> specifying wich pod (docker pod) to use  
        container("docker") {    #-> please use container(template) with "docker" label
        stage ("Checkout SCM") { #-> naming
            git branch: 'main', url: 'https://github.com/denni88dev/may-group-2026-ci.git'   # should print the hostname, runner
        }
        stage ('Check - Unit test, pyTest') {
            sh "ls"
        }
        withCredentials([usernamePassword(credentialsId: 'docker-creds', passwordVariable: 'DOCKER_PASSWD', usernameVariable: 'DOCKE_USER')]) {
        stage ('Docker login') {
            sh "docker login -u ${DOCKE_USER} -p ${DOCKER_PASSWD}"
        }
        stage ('Build image') {
            sh "docker build -t ${DOCKE_USER}/jenkins-flask-app:1.0.0 ."
        }
        stage ('Push image') {
            sh "docker push ${DOCKE_USER}/jenkins-flask-app:1.0.0"
        }
        }
        }
    }
}
