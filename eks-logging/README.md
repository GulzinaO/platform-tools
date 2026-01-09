# EKS Logging with EFK Stack (Elasticsearch, FluentD, Kibana)

This document will help you understand the purpose of logging, the EFK solution and components that we leverage for logging, as well as provide guidance on configuring each application. 

## What is Logging and why is it important?

Logging is the process of collecting, storing, and analyzing system and application events. It helps in monitoring system health, troubleshooting issues, and gaining insights into application performance and security. Effective logging is crucial for maintaining reliable and scalable systems, especially in distributed environments like Kubernetes.

### **What is EFK?**

The **EFK Stack**—which stands for **Elasticsearch, Fluentd, and Kibana**—is one of the most popular open-source solutions for log aggregation and analysis in Kubernetes environments.

Some other popular solutions are: Datadog, Splunk, Graylog, and Sumo Logic.

### **EFK Components & Structure**

1. **Elasticsearch** **Cluster** (Log Storage & Search Engine)
    - A distributed (clustered) and scalable search engine designed to index, store, and retrieve large volumes of log data.
    - In an EFK stack, it acts as the **backend** where logs are stored and indexed for fast retrieval.
2. **Fluentd** (Log Collector & Forwarder)
    - An open-source **log collection agent** that gathers log data from multiple sources.
    - It supports various output destinations, including **Elasticsearch, CloudWatch, Splunk, and BigQuery, etc.**
3. **Kibana** (Log Visualization & Querying)
    - A web-based **visualization and analytics tool** for exploring logs stored in Elasticsearch.
    - Provides an intuitive **dashboard** for monitoring logs, querying specific events, and detecting issues, and setting up alerting.

## **EFK Log flow**

- **Elasticsearch** - Runs as a **StatefulSet** to persist log data reliably. It exposes a service endpoint for Fluentd and Kibana to connect to.
- **Fluentd** - Runs as a **DaemonSet** on each node to collect container logs and send them to Elasticsearch.
- **Kibana** - Runs as a **Deployment** and connects to the Elasticsearch service endpoint for querying and visualization.

![EFK.jpg](./EFK.jpg?raw=true "Diagram")

## How to deploy:

1. **Clone the Repository**
    
    ```
    git clone <repo-url>
    cd eks-logging
    ```
    
2. **Review Configuration**
    - The EFK stack YAML files are located in the `efk-helm-chart/templates/` folder.
    - Adjust values as needed for different environments in the `efk-helm-chart/values/` folder.
3. **Trigger Deployment**
    - The deployment is managed by GitHub Actions and is triggered by pushing changes to the repository branch.
    - The pipeline will deploy the helm chert to the AWS EKS using provided configurations.

## Validation Steps

After deployment, validate that the logging stack is running correctly:

```
kubectl get all -n logging
kubectl get pods -n logging
```

If there are issues, check logs and resource descriptions:

```
kubectl logs -n logging <pod-name>
kubectl describe pod -n logging <pod-name>
```

## Elasticsearch StatefulSet Configuration

As with most k8s applications, the EFK Stack is deployed via Helm with configurations passed via environment variables, with the help of initContainers.

| Env | **Purpose** | **Explanation** |
| --- | --- | --- |
| **`cluster.name`** | Sets the name of the Elasticsearch cluster. | Assigning a unique and descriptive cluster name helps in identifying and managing different environments (e.g., development, staging, production). |
| **`node.name`** | Ensures unique identification of each Elasticsearch node. | Dynamically assigns the node's name based on the pod’s metadata using `valueFrom: fieldRef: fieldPath: metadata.name`. |
| **`discovery.seed_hosts`** | Specifies the initial set of nodes for discovering and forming the cluster. | Lists the addresses of nodes that an Elasticsearch node contacts to discover and join a cluster. Crucial for initial cluster formation. Format: `elasticsearch-0.elasticsearch-svc.logging.svc.cluster.local`. |
| **`cluster.initial_master_nodes`** | Defines the initial set of master-eligible nodes during cluster bootstrapping. | Used during the initial startup of a new cluster to elect the first master node. It should list the node names of all master-eligible nodes. |
| **`ES_JAVA_OPTS`** | Configures Java Virtual Machine (JVM) options for Elasticsearch. | Allows customization of JVM settings, such as heap size, which is critical for performance tuning. Example: `Xms512m -Xmx512m` assigns 512 MB of memory for the JVM heap. |
| **`xpack.security.enabled`** | Enables or disables Elasticsearch's security features. | Setting this variable to `true` enables authentication and authorization. Recommended for production but may be disabled in non-sensitive environments. |

### Init Containers

In addition to the environment variables, the configuration includes init containers that perform essential system-level configurations before the Elasticsearch container starts:

| **Init Container** | **Purpose** | **Explanation** |
| --- | --- | --- |
| **`fix-permissions`** | Ensures the correct file permissions for Elasticsearch to write logs and index data. | Elasticsearch requires the data directory to be writable by the user running the process. This init container sets the correct ownership to user ID `1000`, which is the default Elasticsearch user. Runs `chown -R 1000:1000 /usr/share/elasticsearch/data`. |
| **`increase-vm-max-map`** | Increases the Linux kernel parameter `vm.max_map_count`. | Elasticsearch uses a memory-mapped file system by default, requiring a high `vm.max_map_count`. The default system value is often too low, so this init container sets it to `262144` to avoid potential issues. |
| **`increase-fd-ulimit`** | Increases the file descriptor limit. | Elasticsearch may need more file descriptors than the system’s default limit. This init container increases it to `65536`, ensuring Elasticsearch can open enough files as required. |

### **Verifying the Elasticsearch StatefulSet is operational.**

After the app is deployed, and once the Elasticsearch pods are in the **Running** state, we can check the cluster’s status.

To do this, **port-forward** one of the Elasticsearch pods to access its REST API:

`kubectl port-forward sts_pod_name 9200:9200 -n your_namespace`

Now, from another shell session, check the cluster health by running:

`curl http://localhost:9200/_cluster/health/?pretty`

If everything is set up correctly, you should see an output similar to this:

```json
json
CopyEdit
{
  "cluster_name" : "your-cluster-name",
  "status" : "green",
  "timed_out" : false,
  "number_of_nodes" : 3,
  "number_of_data_nodes" : 3,
  "active_primary_shards" : 8,
  "active_shards" : 16,
  "relocating_shards" : 0,
  "initializing_shards" : 0,
  "unassigned_shards" : 0,
  "delayed_unassigned_shards" : 0,
  "number_of_pending_tasks" : 0,
  "number_of_in_flight_fetch" : 0,
  "task_max_waiting_in_queue_millis" : 0,
  "active_shards_percent_as_number" : 100.0
}
```

The `"status": "green"` indicates a healthy cluster, meaning all nodes are functioning correctly and there are no unassigned shards.

## **Fluentd DaemonSet and RBAC Configuration**

### **Why Does Fluentd Need RBAC?**

In Kubernetes, Role-Based Access Control (RBAC) restricts what a pod can access. Fluentd needs permission to read logs from different pods and namespaces, which requires certain privileges.

### **RBAC Configuration for Fluentd**

1. **ServiceAccount:**
    - Ensures Fluentd operates with only the permissions it needs.
2. **ClusterRole:**
    - Grants Fluentd read access to **pods and namespaces**.
    - Allows it to gather metadata (e.g., pod names, namespaces) for log enrichment.
3. **ClusterRoleBinding:**
    - Binds the ClusterRole to the ServiceAccount, giving Fluentd the necessary permissions.

### **Fluentd DaemonSet**

Fluentd uses several environment variables to configure its connection to Elasticsearch and how it processes logs:

| **Variable** | **Purpose** |
| --- | --- |
| `FLUENT_ELASTICSEARCH_HOST` | The service name of the Elasticsearch cluster (e.g., `elasticsearch-svc.logging.svc.cluster.local`). |
| `FLUENT_ELASTICSEARCH_PORT` | The port on which Elasticsearch listens (default: `9200`). |
| `FLUENT_ELASTICSEARCH_SCHEME` | The protocol used (default: `http`). |
| `FLUENTD_SYSTEMD_CONF` | Disables systemd logs collection, as it's not needed in a containerized environment. |
| `FLUENT_ELASTICSEARCH_LOGSTASH_FORMAT` | Enables Logstash-style index naming for Elasticsearch. |
| `FLUENT_ELASTICSEARCH_LOGSTASH_INDEX_NAME` | Sets the base name for log indices in Elasticsearch (default: `logstash`). |
| `FLUENT_CONTAINER_TAIL_EXCLUDE_PATH` | Excludes Fluentd’s own logs to prevent infinite loops. |
| `FLUENT_CONTAINER_TAIL_PARSER_TYPE` | Defines a regex pattern (filter) to parse logs correctly. |

## **Kibana Deployment Configuration**

**Environment Variables**:

- `ELASTICSEARCH_HOSTS`: Points Kibana to the Elasticsearch service (`elasticsearch-svc.logging.svc.cluster.local:9200`).
- `ELASTICSEARCH_USERNAME & ELASTICSEARCH_PASSWORD`: Retrieved securely from a Kubernetes secret.

## Accessing Kibana and Creating a Data View for Logs

Once the **EFK stack** is deployed, you can access Kibana using its URL and set up a **data view** to start visualizing logs.

### **Create a Data View in Kibana**

A **Data View** (formerly known as an **Index Pattern**) allows Kibana to recognize logs stored in Elasticsearch.

1. **Go to Kibana → Management → Stack Management**
2. Click on **Data Views** (under "Kibana" section).
3. Click **Create data view**.
4. In the **Name** field, enter a descriptive name (e.g., `"Kubernetes Logs"`).
5. In the **Index pattern** field, enter:This matches indices where Fluentd stores logs.
`logstash-*`
6. Set the **Timestamp field** to `"@timestamp"`.
7. Click **Create Data View**.

### **Viewing Logs in Discover**

Now, you can explore logs in **Discover**:

1. Go to **Analytics → Discover**.
2. Select the newly created **"Kubernetes Logs"** data view.
3. You will see logs flowing in real-time.

### **Searching Logs Using KQL (Kibana Query Language)**

KQL helps filter logs quickly. Some useful queries:
| **Query** | **Description** |
| --- | --- |
| `kubernetes.namespace_name: "logging"` | Show logs for all pods in the `logging` namespace. |
| `kubernetes.namespace_name: "proshop-app" AND kubernetes.pod_name: " proshop-app*"` | Show logs for the `proshop-app` pods in the `proshop-app` namespace. |
| `kubernetes.pod_name: "weather-app"` | Show logs for a specific pod. |

## Helpful resources

- [Amazon EKS Documentation](https://docs.aws.amazon.com/eks/latest/userguide/)
- [Fluentd Official Documentation](https://docs.fluentd.org/)
- [Helm Documentation](https://helm.sh/docs/)
- [Elasticsearch Documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)