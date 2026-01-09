# External DNS

## Overview and Architecture
The purpose of deploying external-dns is to automate the management of DNS records in AWS Route53 based on the state of Kubernetes resources like Ingress or Services. This ensures that DNS records are updated dynamically as a Kubernetes workloads change. 
- External-DNS automatically creates, updates, and deletes Route53 DNS records based on Kubernetes Ingress annotations
- External-DNS updates AWS Route53 records by interacting with the AWS API using IAM credentials.

### Key Components

1. IAM Role & Permissions
- IAM Policy with permissions to modify DNS records in Route 53.
- IAM Role assuming this policy with trust relationship to OIDC provider of a cluster
- Also making sure that only specific service account can have permissions to manage dns records. In our case is "external-dns-sa" in kube-system namespace.

2. AWS Route53
- Stores and manages DNS records for domains.
- External-DNS interacts with AWS Route 53 using the AWS API to:
    - Create new DNS records
    - Update existing records
    - Delete records

3. External-DNS Controller (Pod in Kubernetes)
- The main component that continuously monitors Kubernetes resources and manages DNS records.
- Runs as a Helm-managed release in our case.
- Periodically reconciles DNS records to ensure they match the desired state.

4. Resource Sources (Ingress, Service)
- External-DNS supports multiple Kubernetes resource types as sources for DNS records:
    - Ingress: Maps hostnames to backend services.
    - Service (LoadBalancer): Maps public IPs of services to domain names.

5. Service Account 
- This essentially allows only ExternalDNS pods to access Route53 without exposing any static credentials.
- This method requires deploying with RBAC.
- Annotation to the service account with the role arn.


## External-DNS workflow
1. Kubernetes detects changes in resources like:
    - Ingress objects (for host-based routing)
    - Service objects (for LoadBalancer-based routing)
    - When a new Ingress or Service is created, Kubernetes stores the information in the API server.

2. The External-DNS controller runs inside the cluster as a pod in kube-system namespace.
    - It continuously queries the Kubernetes API server to detect new or modified resources with DNS annotations.
    - It filters only the resources with external-dns.alpha.kubernetes.io/hostname annotation.

3. External-DNS queries AWS Route53 to check existing DNS records.
    - If there’s a mismatch between the desired state (from Kubernetes) and the current state (in Route53), External-DNS prepares the necessary updates.

4. If a record does not exist, External-DNS creates an A, TXT and CNAME record.
    - If an existing record needs updates, External-DNS modifies it.
    - If a record is no longer needed, External-DNS deletes it.
    - This is done via AWS API calls using IAM permissions.


## Issues

1. Issue with pod crushing:
    - the external-dns pod was crashing shortly after deploying it. The problem was that helm release was not deployed in "kube-system" namespace.

2. External-dns pod's logs didn't show any updates:
    - pod's running but inactive, so i had to include --log-level=debug to pipeline in order to detect issues.
    - which leads to the next problem.

3. DNS records were not created:
    - the problem was that it automatically created new service account after deploying helm release every time. So i had to set specific service account, with proper annotations pointing to external-dns-role, that helm release should use, and set false to create new service account. 



## How to Run/Execute

1. Create IAM Role with set of permissions to manage DNS Records in AWS Route53.
    - IAM Policy should include permissions such as: create, update, delete dns records.
    - IAM Role, assuming policy, should have trust relationship to cluster's OIDC provider, and to service account in "kube-system" namespace.

2. Create Service Account in kube-system namespace, with annotation to external-dns-role ARN created earlier. 

3. Run: helm pull external-dns/external-dns --version 1.14.2 --untar --destination external-dns/dns-chart

4. Create pipeline code, specifying direction to helm-chart and set serviceAccount.name=external-dns-sa so it uses proper SA created earlier.

5. Check if pod is succesfully running: kubectl get pods -n kube-system | grep dns

6. Create testing deployment to check if external-dns is working properly and creates records in Route53
    - kubectl create deploy test --image=nginx --replicas=1 -n "any-namespace"
    - kubectl expose deployment test --type=ClusterIP --port=80 --target-port=80 --name=test-svc -n "your-namespace"
    - create yaml file for ingress and specify domain that you want. The ingressClassName = nginx. Apply the file
    - Check if ingress attained an address: kubectl get ing "name" -n "namespace" --watch 
    - Shortly after, ingress will aquire load balancer address and it will automatically register new record with your domain name in Route53. 


## Resources

1. Guide on: Automatically Manage DNS Records for Your Microservices in Amazon EKS with ExternalDNS:
- https://community.aws/content/2dxHaSe8R2Kpzqt1wvFMqM5PyLl/navigating-amazon-eks-automating-dns-records-for-microservices-using-externaldns

2. Official K8S GitHub external-dns repository (kubernetes-sigs-external-dns):
- https://github.com/kubernetes-sigs/external-dns

3. Guide on: How to set up ExternalDNS with Amazon EKS? 
- https://repost.aws/knowledge-center/eks-set-up-externaldns

4. Guide on: ExternalDNS with EKS and Route53:
- https://joachim8675309.medium.com/externaldns-with-eks-and-route53-90aa23fa3aba

5. Simple video, explaining on how does external-dns work:
- https://www.youtube.com/watch?v=VSn6DPKIhM8

6. Another short video on this subject:
- https://www.youtube.com/watch?v=lEJ2LtC9IQU