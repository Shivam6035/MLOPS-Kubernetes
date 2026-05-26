# Kubernetes Flask App Deployment 🚀

A production-style beginner Kubernetes project demonstrating how to containerize a Python web application using Docker and deploy it on a local Kubernetes cluster with Minikube.

---

## 📌 Project Overview

This project showcases:

* Building a simple Python web application
* Designing frontend using HTML & CSS
* Containerizing the app using Docker
* Deploying the application into Kubernetes
* Managing deployments and services using `kubectl`
* Running a local Kubernetes cluster using Minikube

This project demonstrates practical DevOps and container orchestration skills relevant for modern cloud-native application development.

---

# 🛠️ Tech Stack

* **Python**
* **Flask**
* **HTML5**
* **CSS3**
* **Docker**
* **Kubernetes**
* **Minikube**
* **Kubectl**

---

# 📂 Project Structure

```bash
kubernetes-project/
│
├── app.py
├── requirements.txt
├── Dockerfile
├── deployment.yaml
├── templates/
│   └── index.html
├── static/
│   └── style.css
└── README.md
```

---

# 1️⃣ Build a Simple Python Application

Create a simple Flask application.

## app.py

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route('/')
def home():
    return render_template("index.html")

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

---

## requirements.txt

```txt
Flask==2.3.2
```

---

## templates/index.html

```html
<!DOCTYPE html>
<html>
<head>
    <title>Kubernetes Test App</title>
    <link rel="stylesheet" href="{{ url_for('static', filename='style.css') }}">
</head>
<body>
    <div class="container">
        <h1>Kubernetes Deployment Successful 🚀</h1>
        <p>Flask App running inside Kubernetes Cluster</p>
    </div>
</body>
</html>
```

---

## static/style.css

```css
body{
    background:#0f172a;
    color:white;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
    font-family:Arial;
}

.container{
    text-align:center;
}
```

---

# 2️⃣ Dockerize the Application

## Dockerfile

```dockerfile
FROM python:3.10-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["python", "app.py"]
```

---

## Build Docker Image

```bash
docker build -t kubernetes-test-app:latest .
```

---

## Check Docker Images

```bash
docker images
```

---

## Run Docker Container

```bash
docker run -p 5000:5000 kubernetes-test-app:latest
```

Application will run on:

```bash
http://localhost:5000
```

---

# 3️⃣ Create Kubernetes Deployment

## deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: kubernetes-test-app

spec:
  replicas: 2

  selector:
    matchLabels:
      app: kubernetes-test-app

  template:
    metadata:
      labels:
        app: kubernetes-test-app

    spec:
      containers:
      - name: kubernetes-test-app
        image: kubernetes-test-app:latest
        imagePullPolicy: Never

        ports:
        - containerPort: 5000

---

apiVersion: v1
kind: Service

metadata:
  name: kubernetes-test-app

spec:
  type: NodePort

  selector:
    app: kubernetes-test-app

  ports:
    - port: 5000
      targetPort: 5000
      nodePort: 30007
```

---

# 4️⃣ Setup Minikube Cluster

## Install Minikube

* Download `.exe`
* Run installer using PowerShell as Administrator
* Restart terminal after installation

---

# 🚀 Minikube Commands

## Start Cluster

```bash
minikube start
```

OR

```bash
minikube start --driver=docker
```

---

## Start Multi-Node Cluster

```bash
minikube start --nodes=2
```

---

## Check Cluster Status

```bash
minikube status
```

---

## View Nodes

```bash
kubectl get nodes -A
```

---

## View All Kubernetes Resources

```bash
kubectl get all -A
```

---

## Stop Cluster

```bash
minikube stop
```

---

## Delete Cluster

```bash
minikube delete
```

Delete all clusters:

```bash
minikube delete --all
```

---

# 5️⃣ Load Docker Image into Minikube

```bash
minikube image load kubernetes-test-app:latest
```

Check available images inside cluster:

```bash
minikube image list
```

---

# 6️⃣ Deploy Application to Kubernetes

## Apply Deployment

```bash
kubectl apply -f deployment.yaml
```

---

## Check Pods

```bash
kubectl get pods
```

---

## Check Services

```bash
kubectl get services
```

---

## Check Endpoints

```bash
kubectl get endpoints
```

---

# 7️⃣ Launch Application

```bash
minikube service kubernetes-test-app
```

This command automatically opens the deployed application in the browser.

---

# 8️⃣ Kubernetes Dashboard

Launch interactive dashboard:

```bash
minikube dashboard
```

Dashboard provides:

* Pod monitoring
* Deployment management
* Service visualization
* Cluster insights

---

# 9️⃣ Delete Deployment

```bash
kubectl delete deployment kubernetes-test-app
```

Delete specific pod:

```bash
kubectl delete pod <pod-name>
```

---

# 📊 Key Kubernetes Concepts Used

| Concept    | Purpose                     |
| ---------- | --------------------------- |
| Pod        | Smallest deployable unit    |
| Deployment | Manages replicas & scaling  |
| Service    | Exposes application         |
| NodePort   | External access             |
| ReplicaSet | Maintains desired pod count |
| Minikube   | Local Kubernetes cluster    |

---

# 🔥 Skills Demonstrated

* Docker Containerization
* Kubernetes Deployments
* Service Exposure
* Cluster Management
* YAML Configuration
* Flask Application Development
* Local DevOps Environment Setup
* Container Orchestration

---

# 📸 Expected Output

After deployment:

✅ Flask application running inside Kubernetes
✅ Multiple pods running
✅ Service exposed via NodePort
✅ Accessible through Minikube service URL

---

# 🎯 Recruiter Highlights

This project demonstrates hands-on experience with:

* Kubernetes fundamentals
* Docker workflow
* Container orchestration
* Local cluster setup
* Deployment automation
* DevOps practices
* Backend deployment lifecycle

---

# 🚀 Future Improvements

* Add CI/CD using GitHub Actions
* Integrate Helm Charts
* Deploy on AWS EKS / GKE
* Add Ingress Controller
* Implement Horizontal Pod Autoscaling
* Add Monitoring using Prometheus & Grafana

---



Aspiring Data Scientist & DevOps Enthusiast
Focused on Cloud, Kubernetes, MLOps, and Scalable AI Systems

---

# ⭐ Conclusion

This project provides a complete beginner-to-intermediate Kubernetes workflow, starting from building a Python application to deploying it into a scalable containerized Kubernetes environment using Docker and Minikube.
