


# 1. Create Deployment
kubectl apply -f deployment/

# 2. Create Service
kubectl apply -f service/

# 3. Create HPA
kubectl apply -f autoscaling/

# 4. Start Load Generator
kubectl apply -f testing/