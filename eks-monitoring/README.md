EKS Monitoring with Prometheus and Grafana Stack

Overview and Architecture
This repository provides a comprehensive solution for monitoring an Amazon EKS (Elastic Kubernetes Service) cluster using Prometheus and Grafana. The stack is designed to collect, store, and visualize metrics from your Kubernetes resources, allowing you to track performance and health in real-time.

Key Components
1. Prometheus: An open-source monitoring and alerting tool used to collect time-series data from Kubernetes nodes, pods, and other components.
2. Grafana: An open-source visualization and monitoring platform that integrates with Prometheus to display data on dashboards.
3. Kubernetes: The environment where Prometheus and Grafana are deployed, monitoring the resources (e.g., pods, nodes, deployments) running within the EKS cluster.

Architecture Flow
Prometheus scrapes metrics from Node Exporter, Kube-State-Metrics, and Kubernetes Metrics Server.

Grafana connects to Prometheus as the data source and displays the collected metrics via intuitive dashboards.

Dashboards include cluster-wide metrics, pod statuses, node utilization, and detailed resource usage (CPU, memory, network, disk).
The entire stack is deployed using customized Helm charts for easy configuration and management within the Kubernetes cluster.

Issues

While setting up and using the EKS monitoring stack, the following challenges may arise:

1. Prometheus Metrics Collection:

Issue: 
   Prometheus may fail to scrape metrics from Kubernetes components.
   * Possible Cause: Incorrect scrape_configs settings in Prometheus configuration or missing service annotations.
   * Solution: Verify scrape job configurations and ensure the configmap.yml file is correct.

2. Grafana Dashboard Not Displaying Data:

Issue: 
   Grafana dashboards show "No Data" or fail to load metrics.
   * Possible Cause: Incorrect data source configuration in Grafana or Prometheus not providing data.
   * Solution: Check Grafana's Prometheus data source configuration, test Prometheus connection, and ensure Prometheus is scraping metrics, check Grafana and Prometheus logs.

3. Authentication Issues in Grafana:

Issue: 
   Unable to log in to Grafana.
   * Possible Cause: Invalid session token or misconfigured authentication settings.
   * Solution: Verify Grafana’s authentication method (built-in or external), reset tokens if necessary, or check the identity provider configuration.

4. Resource Utilization Overload:

Issue: 
   Prometheus or Grafana consumes too much CPU or memory.
   * Possible Cause: Insufficient resource allocation or misconfigured scrape intervals.
   * Solution: Adjust resource requests/limits for Prometheus and Grafana, optimize scrape intervals.


How to Run/Execute
Follow these steps to deploy Prometheus and Grafana in your EKS cluster for monitoring purposes:

1. Prepare your environment:
Ensure kubectl, Helm, and AWS CLI are installed.
Authenticate your AWS CLI and set up kubectl to connect to the EKS cluster.
aws sts get-caller-identity --output text
aws configure sso
setting AWS environment variables
aws eks --region <REGION_NAME> update-kubeconfig --name <CLUSTER_NAME> --profile <PROFILE_NAME>
aws sso login --profile <PROFILE_NAME>

2. Install Helm and Add Repositories:
Add the Prometheus and Grafana Helm chart (I created customized helm charts)

3. Deploy Prometheus:
Install Prometheus using the Helm chart:
helm install prometheus ../prometheus --namespace <NAMESPACE> --values values-dev.yaml

4. Set up a port-forwarding from a local machine (laptop/PC) to a Kubernetes service inside a specific namespace in your Kubernetes cluster. 
kubectl port-forward svc/prometheus 9090:9090 -n <NAMESPACE>

5. Deploy Grafana:
Install Grafana using the Helm chart:
helm install grafana ../grafana --namespace <NAMESPACE> --values values-dev.yaml

Now, access Grafana by navigating to http://localhost:3000 in your browser. The default login credentials are:
Username: admin
Password: admin (you will be prompted to change it upon first login)

6. Access Grafana:
Expose Grafana through a predefined by using AWS ROUTE 53 domain name:
http://grafana-redhat-dev.312redhat.com

7. Configure Data Source in Grafana:
Once logged into Grafana, go to Configuration > Data Sources and add Prometheus as the data source.
Set the URL to http://prometheus.monitoring.svc.cluster.local:9090.

7. Import Kubernetes Dashboards:
Grafana has pre-built dashboards for Kubernetes. You can import one by navigating to + > Import, then use the dashboard ID 315 for Kubernetes monitoring.
Alternatively, create custom dashboards and panels as needed (I used IDs 1860, 7585, 12740, 3662).


Resources
For further reading and more detailed documentation, here are some helpful resources:

Prometheus Documentation: https://prometheus.io/docs/
Grafana Documentation: https://grafana.com/docs/
Kubernetes Documentation: https://kubernetes.io/docs/
Helm Documentation: https://helm.sh/docs/
Kubernetes Monitoring with Prometheus and Grafana: https://github.com/prometheus-community/kube-prometheus
Amazon Documentation: https://docs.aws.amazon.com/secretsmanager/latest/userguide/retrieving-secrets.html

Additional Information
Notes:
The default Prometheus Operator configuration is tailored for Kubernetes environments and is highly scalable.
To adjust scrape intervals or add more custom metrics, you can modify the Prometheus configuration files and redeploy the charts.
Alerts can be configured in Prometheus to notify you about any issues within the cluster, such as CPU or memory usage thresholds.
Troubleshooting:
If you encounter errors like "No Data" in Grafana, first ensure Prometheus is scraping data correctly by querying the Prometheus UI (http://<prometheus-service>:9090/targets) for active endpoints.
Monitor the logs of the Prometheus and Grafana pods to identify potential issues:
bash
Copy
kubectl logs -n monitoring <prometheus-pod-name>
kubectl logs -n monitoring <grafana-pod-name>

