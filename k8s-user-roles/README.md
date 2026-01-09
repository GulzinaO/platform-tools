# Kubernetes User Roles

## Overview and Architecture
This project enhances security by configuring a **ReadOnly Kubernetes user role**, mapped to an AWS IAM role. It restricts developer access in the production environment by preventing sensitive operations such as `kubectl exec` and access to Kubernetes secrets. The implementation follows **Kubernetes RBAC best practices** and maintains production-grade security standards. The workflow automates role configurations using Terraform and GitHub Actions.

### Architecture Highlights:

1. **AWS IAM Role Integration:**
    - The Kubernetes user is mapped to the `DeveloperProdAccessRole` IAM role, enabling authentication via the cluster’s OIDC provider.
2. **RBAC Configuration:**
    - A **ClusterRole** grants read-only access to essential Kubernetes resources such as ConfigMaps, Pods, and Deployments.
    - **ClusterRoleBinding** associates the IAM-mapped user with the read-only ClusterRole.
3. **Security Enhancements:**
    - Prohibits `kubectl exec` access by omitting the `exec` verb from RBAC permissions.
    - Denies access to Secrets by **excluding** them from the ClusterRole.
4. **Automation:**
    - The deployment process is automated using **Helm** to deploy Kubernetes RBAC resources and **Terraform** to configure EKS IAM role mappings using ConfigMap `aws-auth`.
        - The aws-auth ConfigMap maps the AWS IAM role DeveloperProdAccessRole (24b_Redhat_developer_prod_Access_Role) to a Kubernetes user developer-prod-readonly.
        - This mapping is defined in /k8s-user-roles/example_aws-config-map.yaml.
        - The purpose of this mapping is to allow developers ReadOnly access to the cluster while enforcing security best practices.
        - The user is explicitly restricted from running privileged commands (kubectl exec) and accessing Kubernetes secrets to protect database credentials and other sensitive information.
    - **GitHub Actions (`deploy-platform-tools.yaml`)** automates the deployment of these configurations to the Kubernetes cluster.

## Issues
1. **RBAC Misconfigurations:**
    - Initially, permissions were too permissive, accidentally allowing secret access and `kubectl exec`. This was resolved by refining the ClusterRole.
2. **Terraform Errors:**
    - Incorrect handling of multi-line strings in Terraform was fixed using `<<EOF` syntax for improved readability and correctness.
3. **IAM Role Mapping Challenges:**
    - Incorrectly referenced IAM role ARNs caused authentication failures. This was corrected by ensuring the proper mapping in the `aws-auth` ConfigMap.
4. **GitHub Actions Workflow Failures:**
    - The workflow pipeline encountered namespace issues during deployment. Ensuring that the namespace was explicitly defined in the manifests fixed this.
5. **Cluster Authentication Problems due to Incorrect `aws-auth` ConfigMap Configuration:**
    - Cluster authentication issues arose due to an incorrectly configured Helm Chart resource, which replaced all `mapRoles` in the `aws-auth` ConfigMap. This resulted in authentication failures for the Kubernetes cluster.
    - The issue was resolved by restoring the previous configuration of the `aws-auth` ConfigMap and correctly appending the necessary changes through Terraform code.

## How to Run/Execute
### Prerequisites:
- Access to an **AWS EKS Cluster**.
- An **IAM role** (`DeveloperProdAccessRole`) with read-only permissions.
- GitHub Actions workflow access to the **Platform Tools Repository**.


### Deployment Steps:
1. **Create IAM Role:**
    - Ensure `DeveloperProdAccessRole` exists with a trust policy for the EKS OIDC provider.
    - Attach a read-only policy to this role.
2. **Configure RBAC using Helm Chart:**
    - Create a **ClusterRole** with read-only access
    - Create a **ClusterRoleBinding** to associate the IAM-mapped user with the read-only ClusterRole
3. **Automate with Terraform:**
    - Define Terraform resources for **IAM role mappings by adding MaoRoles for** `DeveloperProdAccessRole`.
    - Use the `eks-auth` Terraform provider to automate ConfigMap updates.
    - Submit a PR to the **terraform-infra repository** with your requested changes.
4. **Deploy with GitHub Actions:**
    - Modify `deploy-platform-tools.yaml` to include:
        - Deploying RBAC resources with Helm Chart
        - Validation steps to check permissions.
5. **Validation & Testing:**
    - Assume the IAM role and verify **read-only** permissions.
    - Ensure that:
        - `kubectl get pods` works ✅
        - `kubectl exec` is **denied** ❌
        - `kubectl get secrets` is **denied** ❌

## Resources
1. [Kubernetes RBAC Documentation](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
2. [AWS EKS Best Practices for Security](https://aws.github.io/aws-eks-best-practices/)
3. [Terraform Kubernetes Provider](https://registry.terraform.io/providers/hashicorp/kubernetes/latest/docs)
4. [GitHub Actions Documentation](https://docs.github.com/en/actions)
5. [Helm Documentation](https://helm.sh/docs/)

## Additional Information
- The **least privilege principle** was strictly enforced.
- Terraform and GitHub Actions ensure **automation & repeatability**.
- Debugging IAM and RBAC configurations provided **valuable insights** into Kubernetes security best practices.
