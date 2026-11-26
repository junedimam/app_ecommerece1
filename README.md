# FlixStore E-Commerce Platform

A cloud-native, microservices-based e-commerce application built for modern deployment on AWS EKS. The project combines a Next.js storefront with backend services, containerized infrastructure, Kubernetes orchestration, and Terraform-based AWS provisioning.

## Overview

FlixStore is designed as a scalable online shopping platform with:

- A customer-facing frontend built with Next.js
- Multiple backend services for authentication, catalog, cart, and payments
- Cloud-native deployment using Docker, Kubernetes, and Terraform
- Monitoring with Prometheus and Grafana
- Integration with AWS services including EKS, ECR, and S3 for product images
- CI/CD automation for building and deploying application resources

## Architecture

```text
+------------------+      +------------------+      +------------------+
| Frontend         | ---> | Auth Service     | ---> | MongoDB          |
| Next.js          |      | :5001            |      | Stateful Set     |
+------------------+      +------------------+      +------------------+
         |
         |      +------------------+      +------------------+
         +----> | Product Catalog  | ---> | MongoDB          |
                | :5002            |      | Stateful Set     |
                +------------------+      +------------------+

         |
         |      +------------------+      +------------------+
         +----> | Cart Service     | ---> | MongoDB          |
                | :5003            |      | Stateful Set     |
                +------------------+      +------------------+

         |
                +------------------+      +------------------+
                | Payment Service  | ---> | MongoDB          |
                | :5005            |      | Stateful Set     |
                +------------------+      +------------------+

Monitoring: Prometheus + Grafana
Storage: AWS S3 for product images
Platform: AWS EKS + Terraform + GitHub Actions
```

## Core Features

- User registration and authentication
- Product catalog browsing and search
- Shopping cart operations
- Payment service integration
- Image hosting via S3 and public access configuration
- Containerized service deployment
- Kubernetes-based orchestration
- Monitoring and alerting dashboard
- Automated deployment pipeline

## Project Structure

```text
.
├── .github/
├── frontend/
│   ├── app/
│   ├── public/
│   ├── Dockerfile
│   ├── next.config.js
│   ├── package.json
│   └── tsconfig.json
├── services/
│   ├── auth-service/
│   ├── cart-service/
│   ├── payment-service/
│   └── product-catalog/
├── terraform/
├── k8s/
├── monitoring/
├── deploy.sh
├── package.json
├── README.md
├── sonar-project.properties
├── package-lock.json
└── .gitignore
```

## Tech Stack

### Frontend
- Next.js 14
- React 18
- TypeScript
- Tailwind-ready app structure (extendable)

### Backend Services
- Node.js-based microservices
- MongoDB persistence per service
- REST-style APIs for application interactions

### Infrastructure
- AWS EKS
- Docker
- Terraform
- Kubernetes manifests
- Amazon ECR
- Amazon S3

### Observability
- Prometheus
- Grafana
- Alertmanager
- Email alerts through Gmail app password integration

### CI/CD
- GitHub Actions
- Docker image build and push
- Deployment automation via shell scripts

## Microservices

| Service | Port | Description |
|---------|------|-------------|
| Auth Service | 5001 | User authentication and registration |
| Product Catalog | 5002 | Product listing and catalog management |
| Cart Service | 5003 | Shopping cart operations |
| Payment Service | 5005 | Payment processing workflow |
| Frontend | 3000 | Customer-facing application |

## Local Development

### Prerequisites

- Node.js 18+
- npm
- Docker
- Docker Compose
- AWS CLI (for deployment)

### Start the project locally

```bash
# Start supporting services

docker-compose up -d

# Install frontend dependencies
cd frontend
npm install
npm run dev
```

Open the app in your browser at:

```text
http://localhost:3000
```

## Deployment to AWS

### 1. Configure AWS credentials

```bash
aws configure
```

### 2. Deploy infrastructure

```bash
cd terraform
terraform init
terraform apply
```

### 3. Deploy application

```bash
cd ..
./deploy.sh
```

## Accessing the Application

After deployment, inspect the Ingress and public-facing LoadBalancer service:

```bash
kubectl get ingress -n flixstore -o wide
kubectl get svc -n flixstore -o wide
```

To print the Ingress address, if one is configured:

```bash
kubectl get ingress -n flixstore -o jsonpath='{.status.loadBalancer.ingress[0].hostname}{.status.loadBalancer.ingress[0].ip}{"\\n"}'
```

To inspect a LoadBalancer service address (replace `SERVICE_NAME` with the actual service name):

```bash
kubectl get svc SERVICE_NAME -n flixstore -o jsonpath='{.status.loadBalancer.ingress[0].hostname}{.status.loadBalancer.ingress[0].ip}{"\\n"}'
```

The returned value may be a public IP address or a DNS hostname. On AWS EKS, a LoadBalancer commonly returns an AWS load balancer hostname rather than a fixed public IP. Do not copy a temporary IP from DNS lookup of that hostname: AWS may change it. For a stable endpoint, use the load balancer hostname with a DNS alias/CNAME, or configure a static address solution such as an AWS Elastic IP with a supported load balancer setup.

### Connect a domain name to the application

1. Make sure the Ingress routes your chosen hostname to the frontend service (typically service `frontend`, port `3000`).
2. Get the public Ingress/load balancer hostname using the commands above.
3. Add a DNS record at your DNS provider:
   - **Route 53:** create an `A` record with **Alias** enabled and select the load balancer as the target.
   - **Other DNS providers:** create a `CNAME` for a subdomain such as `shop.example.com` pointing to the AWS load balancer hostname. A CNAME generally cannot be used at the zone apex (for example, `example.com`); use your provider's ALIAS/ANAME or flattening option there.
4. Configure the Ingress host to match the DNS name. For example, use `shop.example.com` for both the Ingress rule and DNS record.
5. Allow DNS propagation, then visit `http://shop.example.com`. Configure TLS/HTTPS on the Ingress before using `https://`.

DNS example (replace the hostname with the value reported by Kubernetes):

```text
Record type: CNAME
Name:        shop
Target:      <AWS load balancer hostname>
TTL:         300
```

A DNS record does not create or reserve a public IP. If your Ingress reports an IP address, you can create an `A` record pointing to that IP, but verify that the address is static and remains assigned to the load balancer. Otherwise, use the AWS load balancer DNS name with an alias/CNAME record.

## Monitoring and Alerts

The project includes Prometheus, Grafana, and Alertmanager for observability and alert handling.

### Grafana access

```bash
kubectl get svc -n monitoring grafana -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
```

Default credentials:

- Username: `admin`
- Password: `admin123`

### Email alerts

The deployment supports Gmail-based notifications for Prometheus Alertmanager and Grafana.

1. Enable 2-Step Verification on the Gmail account
2. Create an App Password
3. Store it in the Kubernetes secret named `grafana-smtp`

```bash
kubectl create secret generic grafana-smtp \
  --namespace monitoring \
  --from-literal=smtp-user="your-alert-email@gmail.com" \
  --from-literal=smtp-password="YOUR_GMAIL_APP_PASSWORD" \
  --dry-run=client -o yaml | kubectl apply -f -
```

## S3 Product Image Storage

Terraform creates an S3 bucket for product images. Example upload:

```bash
aws s3 cp ./image.jpg s3://flixstore-product-images-XXXXX/products/
```

## CI/CD Pipeline

The repository includes GitHub Actions-based automation for:

1. Test stage
2. Build and push Docker images to ECR
3. Deploy updates to EKS

## Required GitHub Secrets

For CI/CD, configure these secrets in the repository:

- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `AWS_ACCOUNT_ID`

## Repository Summary

FlixStore demonstrates a full-stack, production-oriented microservices architecture with infrastructure automation, monitoring, and deployment workflows. It is suitable for learning cloud-native application development and can be extended with additional business features, security improvements, and advanced deployment automation.

## License

This project is currently set to the ISC license in package metadata unless otherwise updated.

## Contributing

Contributions are welcome. Open an issue or submit a pull request with your proposed improvements.

## Project Status

This repository is active as a sample cloud-native application and is structured for extension with additional business features, security improvements, and advanced deployment automation.
