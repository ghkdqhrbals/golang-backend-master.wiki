We use multiple service to automatically deploy our service   
Service|Role
-------|--------
AWS-Elastic Kubernetes Service|내용 2
AWS-Elastic Container Registry|내용 10
AWS-Relational Database Service|내용 6
AWS-secrets-manager|내용 10
AWS-Route-53|내용 10
AWS-Identity and Access Management|내용 10

 
```yaml
name: Deploy to production
on:
  push:
    branches: [ latest ]
```

```yaml
jobs:
  build:
    name: Build image
    runs-on: ubuntu-latest
```

```yaml
    steps:
    - name: Check out code
      uses: actions/checkout@v3

    - name: Install kubectl
      uses: azure/setup-kubectl@v2.0 # default is latest stable
      id: install
      
    - name: Configure AWS credentials
      uses: aws-actions/configure-aws-credentials@v1
      with:
        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        aws-region: ap-northeast-2
        
    - name: Login to Amazon ECR
      id: login-ecr
      uses: aws-actions/amazon-ecr-login@v1
    
    - name: Load secrets and save in app.env
      run: aws secretsmanager get-secret-value --secret-id db_for_golang --query SecretString --output text | jq -r 'to_entries|map("\(.key)=\(.value)")|.[]' > app.env

    - name: Build, tag, and push image to Amazon ECR
      env:
        ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
        ECR_REPOSITORY: simplebank
        IMAGE_TAG: ${{ github.sha }}
      run: |
        docker build -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG -t $ECR_REGISTRY/$ECR_REPOSITORY:latest .
        docker push -a $ECR_REGISTRY/$ECR_REPOSITORY

    - name: Update kube config
      run: aws eks update-kubeconfig --name golang-backend-cluster --region ap-northeast-2
    
    - name: Deploy image to AWS EKS
      run: |
        kubectl apply -f eks/aws-auth.yaml
        kubectl apply -f eks/deployment.yaml
        kubectl apply -f eks/service.yaml
        kubectl apply -f eks/issuer.yaml
        kubectl apply -f eks/ingress.yaml
```