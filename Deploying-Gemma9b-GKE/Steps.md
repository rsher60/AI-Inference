
## Step 1: Open your terminal and paste these variables to lock down your  infrastructure zone. I am based in Calgary and the nearest zone to me is :(northamerica-northeast2):

```
export REGION="northamerica-northeast2"
export ZONE="northamerica-northeast2-a"
export CLUSTER_NAME="gemma-cluster"
```

## Step 2: Run this command to stand up the fundamental GKE control plane structure

```
gcloud container clusters create $CLUSTER_NAME \
    --region=$REGION \
    --num-nodes=1 \
    --machine-type=e2-standard-4
```
**Note:** Based on my learning, I could have saved more cost by switching to a lower machine type like  

## Step 3: This builds out the dedicated hardware pool. The pool explicitly carries a standard GKE NoSchedule taint to protect the hardware resource from small, unintended overhead pods

```
gcloud container node-pools create gpu-pool \
    --cluster=$CLUSTER_NAME \
    --region=$REGION \
    --node-locations=$ZONE \
    --machine-type=g2-standard-8 \
    --accelerator=type=nvidia-l4,count=1 \
    --num-nodes=1 \
    --enable-autoscaling --min-nodes=1 --max-nodes=2 \
    --node-taints=nvidia.com/gpu=present:NoSchedule
```

## Step 4: Before executing the server deployment, inject your active token so the container has access to pull down the gated repository

```
kubectl create secret generic hf-secret \
    --from-literal=HF_TOKEN="your_huggingface_read_token_here"
```

## Step 5: Write the Production FP8 Manifest File (gemma-fp8.yaml)

```
cat <<EOF > gemma-fp8.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: vllm-gemma-fp8
  namespace: default
  labels:
    app: vllm-gemma
spec:
  replicas: 1
  selector:
    matchLabels:
      app: vllm-gemma
  template:
    metadata:
      labels:
        app: vllm-gemma
    spec:
      nodeSelector:
        cloud.google.com/gke-accelerator: nvidia-l4
      tolerations:
      - key: "nvidia.com/gpu"
        operator: "Exists"
        effect: "NoSchedule"
      containers:
      - name: vllm-server
        image: vllm/vllm-openai:latest
        command: ["python3", "-m", "vllm.entrypoints.openai.api_server"]
        args:
        - "--model"
        - "neuralmagic/gemma-2-9b-it-FP8"
        - "--port"
        - "8000"
        - "--gpu-memory-utilization"
        - "0.85"
        env:
        - name: HF_TOKEN
          valueFrom:
            secretKeyRef:
              name: hf-secret
              key: HF_TOKEN
        - name: HF_HOME
          value: /data
        ports:
        - containerPort: 8000
          name: http
        resources:
          limits:
            cpu: "4"
            memory: 16Gi
            nvidia.com/gpu: "1"
          requests:
            cpu: "2"
            memory: 12Gi
            nvidia.com/gpu: "1"
        volumeMounts:
        - mountPath: /data
          name: model-storage
      volumes:
      - name: model-storage
        emptyDir: {}
---
apiVersion: v1
kind: Service
metadata:
  name: vllm-gemma-service
  namespace: default
  labels:
    app: vllm-gemma
spec:
  type: LoadBalancer
  ports:
  - port: 80
    targetPort: 8000
    protocol: TCP
    name: http
  selector:
    app: vllm-gemma
EOF
```

## Steps 6: Launch and Track the Rollout Status

```
kubectl apply -f gemma-fp8.yaml
```

```
kubectl rollout status deployment/vllm-gemma-fp8 --timeout=15m
```

## Step 7: Check Live logs and grab Endpoint

```
kubectl logs deployment/vllm-gemma-fp8 -c vllm-server --tail=50 -f
```

## Step 8: Obtain your External IP of your Load balancer

```
kubectl get svc vllm-gemma-service
```