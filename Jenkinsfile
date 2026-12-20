
stage('Deploy to Kubernetes') {
    steps {
        sh """
            cat > deployment.yaml <<EOF_DEPLOY
apiVersion: apps/v1
kind: Deployment
metadata:
  name: jenkins-pipeline
  labels:
    app: jenkins-pipeline
spec:
  replicas: 2
  selector:
    matchLabels:
      app: jenkins-pipeline
  template:
    metadata:
      labels:
        app: jenkins-pipeline
    spec:
      containers:
        - name: jenkins-pipeline
          image: ${DOCKER_IMAGE}
          imagePullPolicy: Always
          ports:
            - containerPort: 8080
          readinessProbe:
            tcpSocket:
              port: 8080
            initialDelaySeconds: 10
            periodSeconds: 5
          resources:
            requests:
              cpu: "100m"
              memory: "256Mi"
            limits:
              cpu: "500m"
              memory: "512Mi"
EOF_DEPLOY

            cat > service.yaml <<EOF_SERVICE
apiVersion: v1
kind: Service
metadata:
  name: jenkins-pipeline
  labels:
    app: jenkins-pipeline
spec:
  type: NodePort
  selector:
    app: jenkins-pipeline
  ports:
    - port: 80
      targetPort: 8080
      nodePort: 30080
EOF_SERVICE

            kubectl apply -f deployment.yaml
            kubectl apply -f service.yaml
            kubectl rollout status deployment/jenkins-pipeline --timeout=180s
            kubectl get pods,svc -l app=jenkins-pipeline
        """
    }
}
