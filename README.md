# Application-Deploy-Using-AKS

# 🗳️ Example Voting App on Azure Kubernetes Service (AKS)

This project demonstrates how to deploy the **Example Voting App** on **Azure Kubernetes Service (AKS)**.  
The app consists of multiple microservices:
- **Vote** (Frontend for voting between options)
- **Result** (Frontend to display results)
- **Worker** (Background processor)
- **Redis** (Message broker)
- **Postgres DB** (Database)

---

## 🚀 Architecture



---

## 📦 Prerequisites

Make sure you have the following installed:

- [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli)  
- [kubectl](https://kubernetes.io/docs/tasks/tools/)  
- [Helm (optional)](https://helm.sh/docs/intro/install/)  
- [Docker](https://docs.docker.com/get-docker/)  
- An [Azure account](https://azure.microsoft.com/) with AKS enabled  

---

## ⚙️ Steps to Deploy

### 1️⃣ Create a Resource Group
```bash
az group create --name prashant --location eastus
````

### 2️⃣ Create AKS Cluster

```bash
az aks create \
  --resource-group prashant \
  --name my-AKS-Cluster \
  --node-count 2 \
  --enable-addons monitoring \
  --generate-ssh-keys
```

### 3️⃣ Connect to AKS Cluster

```bash
az aks get-credentials --resource-group prashant --name my-AKS-Cluster
```

### 4️⃣ Clone the Repository

```bash
git clone https://github.com/<your-username>/example-voting-app-aks.git
cd example-voting-app-aks
```

### 5️⃣ Deploy Kubernetes Manifests

```bash
kubectl apply -f k8s-specifications/
```

### 6️⃣ Verify Deployments & Services

```bash
kubectl get pods
kubectl get svc
```

---

## 🌐 Accessing the Application

### Option A: Port Forward (Quick Test)

```bash
kubectl port-forward svc/vote 8080:80
![WhatsApp Image 2025-09-04 at 15 11 57_118a857f](https://github.com/user-attachments/assets/922d0c75-fcb1-43ec-9815-3dcc3647d415)

kubectl port-forward svc/result 8081:80
![WhatsApp Image 2025-09-04 at 15 12 51_6af0d145](https://github.com/user-attachments/assets/9b312160-bb76-42ac-9b39-2aaef4df60c3)

```

Now open in browser:

* Vote App → [http://localhost:8080](http://localhost:8080)
* Result App → [http://localhost:8081](http://localhost:8081)

### Option B: Expose with LoadBalancer (Recommended for Azure)

Edit `vote-service.yaml` and `result-service.yaml` inside `k8s-specifications/`:

```yaml
type: LoadBalancer
```

Re-apply:

```bash
kubectl apply -f k8s-specifications/
```

Check external IPs:

```bash
kubectl get svc vote result
```

Then access using:

* `http://<EXTERNAL-IP>:8080` → Vote App
* `http://<EXTERNAL-IP>:8081` → Result App

---

## 📊 Project Structure

```
example-voting-app/
│── vote/                  # Voting frontend
│── result/                # Result frontend
│── worker/                # Background processor
│── k8s-specifications/    # Kubernetes YAMLs
│── docker-compose.yml     # Docker compose setup
│── README.md              # Project documentation
```

---

## ✅ Verification

Check running pods and services:

```bash
kubectl get all
```

---

p page)** section in the README for more GitHub presentation?
```
