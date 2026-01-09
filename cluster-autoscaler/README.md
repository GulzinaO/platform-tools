# Cluster Autoscaler

## Overview and Architecture
[Provide an overview of the Cluster Autoscaler and its architecture here]
![![alt text](https://)](image.png)
###Cluster Autoscaler is a tool responsible to automatically:
- Scale Up: When the Cluster Autoscaler detects that there are pending pods that cannot be scheduled due to a lack of resources, it triggers the Auto Scaling Group to add more EC2 instances to the cluster.
- Scale Down: When nodes are underutilized (i.e., nodes are running fewer workloads than they are capable of handling), the Cluster Autoscaler checks if the nodes can be safely removed and scales down the Auto Scaling Group accordingly.
    This allows your Kubernetes environment to optimize costs and improve the availability and performance of applications without manual intervention.

The Cluster Autoscaler is designed to interact with the cloud provider's API (in this case, AWS for EKS) to scale the underlying infrastructure based on Kubernetes workload demands. Below is a simplified breakdown of its components and flow:
- Cluster Autoscaler is deployed as a Deployment in the kube-system namespace.
- It runs as a set of containers in the cluster and is configured to interact with the cloud provider's Auto Scaling Groups (ASGs) for scaling operations.
- The Cluster Autoscaler integrates with the AWS Auto Scaling Groups to manage the scaling of EC2 instances. It can discover Auto Scaling Groups using tags and then adjust the number of EC2 instances (nodes) in those groups based on the cluster's needs.
- Service Account and IAM Role: Cluster Autoscaler requires an IAM Role to interact with the AWS API to manage EC2 instances and Auto Scaling Groups. The role grants permissions to perform actions like DescribeAutoScalingGroups, UpdateAutoScalingGroup, and TerminateInstances.
- Kubernetes Scheduler: The Kubernetes scheduler attempts to place pods on nodes based on resource requests (CPU, memory).
If there are not enough resources available on the existing nodes, the Cluster Autoscaler will trigger the scaling of the cluster.

 How It Works (Flow):

1. The Kubernetes Scheduler attempts to place a pod on a node.
2. If no resources are available, the pod remains unscheduled.
3. The Cluster Autoscaler detects unscheduled pods and checks if scaling up is required.
4. If scaling up is needed, the Cluster Autoscaler requests the AWS Auto Scaling Groups to launch additional EC2 instances (nodes).
5. Once the new nodes are up, the Kubernetes Scheduler schedules the pending pods.
6. Cluster Autoscaler monitors node utilization and triggers a scale-down when necessary.
7. It terminates nodes by ensuring no disruption to essential system pods.



## Issues
[Document any issues faced while working on this project]
1. Faced issues with image version of Cluster Autoscaler "imagePullPolicy" - to solve this I updated the Cluster Autoscaler version
2. If new instances are created dynamically as part of the autoscaling process, they won’t be covered by this policy, so the Cluster Autoscaler will fail to interact with those instances unless you update the policy, i update the Resource from specific ARN with wilrdcard "*".
3. In Terraform configuration faced the error "multi-line strings" , the EOF syntax made it easier and cleaner. Explanation of EOF:
- start of the block: The <<EOF at the beginning marks the start of the multi-line string.
<< indicates the start of a heredoc, and EOF is the delimiter used to define the start and end of the string.
- end of the block: The EOF at the end marks the end of the string. It tells Terraform to stop reading the string when it encounters EOF on its own line.
- preserved Formatting: The content between <<EOF and EOF is treated as raw text, preserving the format, including any indentation, newlines, and spaces.
4. Another issue I encountered was a misspelling of 'OIDC' in the policy, which caused an 'AccessDenied' error when trying to create the autoscaler. After correcting the policy in the IAM role, the problem was resolved.


## How to Run/Execute
[Instructions on how to deploy and manage the Cluster Autoscaler]
1. Create the IAM Role for Cluster Autoscaler (CA) - this role should have the appropriate permisions to interact with EC2 and Auto Scalling Groups
2.Create ServiceAccount  and annotate the IAM role ARN.
3.Create Role and RoleBinding for Custer Austoscaler - Role will grant specific permissions withing the namespace to allow autoscaler to: watch, list, create, update and delete resources related to pod scheduling. THis Role need to be bind with the Cluster Autoscaler ServiceAccount using RoleBinding.
4. Create ClusterRole and ClusterRoleBinidng for Cluster Autoscaler - ClusterRole allow to manage nodes and node groups and watch cluster events. The ClusterRole then will bind with Cluster Autoscaler ServiceAccount through ClusterRoleBinding.
5. Deploy the Cluster Autoscaler in Kubernetes - create deployment file.
6. Apply the Deployment - run "kubectl apply -f <nameofdeployment.yaml>
7. Verify the Cluster Autoscaler Running - "kubectl get pods -n <namespace>
8. Test the functionality of Cluster Autoscaler - run a pod that will trigger a scale-up and observe the Auto Scalling Group in AWS, then scale-down.
      - kubectl get nodes (check the number of nodes)
      - kubectl create deployment nginx --image=nginx --replicas=2
      - kubectl scale deployment nginx --replicas=20
      - kubectl get nodes (it might take few good minutes before you see the scaling up)
      - kubectl get pods (after scaling up, you can monitor the pods to see how they are scheduled. Some of the pods may initially be in the Pending state as they wait for available resources.)
      - kubectl scale deployment nginx --replicas=2 or delete the deployment
      - kubectl get nodes (it might take up to 20 minutes to see the scaling down of nodes)
9. Update the GitHub ACtions workflow.

## Resources
[List any useful resources such as articles, documentation, or courses]

Check the AWS best practices: https://docs.aws.amazon.com/eks/latest/best-practices/cas.html
Guide to create the autoscaler: https://www.kubecost.com/kubernetes-autoscaling/kubernetes-cluster-autoscaler/
Helm package information: https://docs.aws.amazon.com/eks/latest/userguide/helm.html
Versions of autoscaler: https://github.com/kubernetes/autoscaler/releases
AWS best practices for autoscaler: https://aws.github.io/aws-eks-best-practices/cluster-autoscaling/
Guide to create the autocluster (another source): https://github.com/antonputra/tutorials/tree/main/lessons/070
Youtube source for a better understanding: https://www.youtube.com/watch?v=2TC9V2-XRX0&t=556s
FAQ about autoscaler: https://github.com/kubernetes/autoscaler/blob/master/cluster-autoscaler/FAQ.md
More info about autoscaler: https://github.com/kubernetes/autoscaler/blob/master/cluster-autoscaler/README.md#releases
Support: https://chatgpt.com
Terraform: https://www.youtube.com/watch?v=GSXx8AZjKK4&t=525s
Terraform modules: https://www.youtube.com/watch?v=9w3ZFBvdVNc



## Additional Information
[Any other relevant information]
Working on this task required to pay attention to small details and numbers. It was also a great learning experience, allowing me to apply and integrate all the knowledge I have accumulated.
