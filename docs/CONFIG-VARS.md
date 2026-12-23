# List of Valid Configuration Variables

Supported configuration variables are listed in the table below.  All variables can also be specified on the command line.  Values specified on the command line will override all values in configuration defaults files.

- [List of Valid Configuration Variables](#list-of-valid-configuration-variables)
  - [BASE](#base)
  - [Cloud](#cloud)
    - [Authentication](#authentication)
  - [Jump Server](#jump-server)
  - [Storage](#storage)
    - [Storage for AWS](#storage-for-aws)
    - [Storage for Azure](#storage-for-azure)
    - [Storage for Google Cloud](#storage-for-google-cloud)
    - [NFS Storage](#nfs-storage)
      - [RWX Filestore](#rwx-filestore)
      - [Azure](#azure)
      - [AWS](#aws)
      - [Google Cloud](#google-cloud)
  - [SAS Software Order](#sas-software-order)
  - [SAS API Access](#sas-api-access)
  - [Container Registry Access](#container-registry-access)
  - [Ingress](#ingress)
  - [Load Balancer](#load-balancer)
  - [TLS](#tls)
  - [PostgreSQL](#postgresql)
  - [CAS](#cas)
  - [CONNECT](#connect)
  - [Workload Orchestrator](#workload-orchestrator)
  - [Miscellaneous](#miscellaneous)
  - [Multi-Zone Pod Distribution](#multi-zone-pod-distribution)
  - [High Availability (HA) for Stateless Services](#high-availability-ha-for-stateless-services)
  - [Third-Party Tools](#third-party-tools)
    - [Cert-manager](#cert-manager)
    - [Cluster Autoscaler](#cluster-autoscaler)
    - [Contour](#contour)
    - [EBS CSI Driver](#ebs-csi-driver)
    - [Azure managed disk CSI Driver](#azure-managed-disk-csi-driver)
    - [GCP Persistent Disk CSI Driver](#gcp-persistent-disk-csi-driver)
    - [Ingress-nginx](#ingress-nginx)
    - [Metrics Server](#metrics-server)
    - [NFS Client](#nfs-client)
    - [Postgres NFS Client](#postgres-nfs-client)

## BASE

| Name | Description | Type | Default | Required | Notes | Tasks |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| DEPLOY | Whether to deploy the SAS Viya platform and SAS Viya Platform Deployment Operator or stop at generating kustomization.yaml and manifests | bool | true | false | This flag can also prevent the uninstall of both the SAS Viya platform and SAS Viya Platform Deployment Operator | viya |
| SINGLESTORE_PAUSE_ON_UNINSTALL | Whether to pause SingleStore (SAS SpeedyStore) clusters and wait for their pods to terminate before uninstalling the SAS Viya platform | bool | true | false | Skipped when no SingleStore cluster exists in the namespace. | viya |
| SINGLESTORE_PAUSE_TIMEOUT | Maximum time, in seconds, to wait for SingleStore pods to terminate after pausing | int | 1800 | false | The uninstall fails if the pods have not terminated in time. Increase for large databases with long snapshots. | viya |
| LOADBALANCER_SOURCE_RANGES | IP addresses to allow to reach the ingress | [string] | | true | When deploying in a cloud environment, be sure to add the cloud NAT IP address. Supports both IPv4 (e.g., "10.0.0.0/8") and IPv6 (e.g., "2001:db8::/32") CIDR notation. | baseline, viya |
| BASE_DIR | Path to store persistent files | string | $HOME | false | | all |
| KUBECONFIG | Path to kubeconfig file | string | | true | | viya |
| V4_CFG_SITEDEFAULT | Path to sitedefault file | string | | false | When not set, [sitedefault](../examples/sitedefault.yaml) is used. | viya |
| V4_CFG_SSSD | Path to sssd file | string | | false | | viya |
| V4_DEPLOYMENT_OPERATOR_ENABLED | Whether to install the [SAS Viya Platform Deployment Operator](https://documentation.sas.com/?cdcId=itopscdc&cdcVersion=default&docsetId=itopscon&docsetTarget=p0839p972nrx25n1dq264egtgrcq.htm) in the cluster and use it to deploy the SAS Viya platform | bool | true | false | If this value is set to false, the [sas-orchestration command](https://documentation.sas.com/?cdcId=itopscdc&cdcVersion=default&docsetId=itopscon&docsetTarget=p0839p972nrx25n1dq264egtgrcq.htm) is instead used to deploy SAS Viya. | viya |
| V4_DEPLOYMENT_OPERATOR_SCOPE | Where the SAS Viya Platform Deployment Operator should watch for SASDeployments | string | "cluster" | false | [namespace, cluster] [Additional documentation](https://documentation.sas.com/?cdcId=itopscdc&cdcVersion=default&docsetId=dplyml0phy0dkr&docsetTarget=n137b56hwogd7in1onzys95awxqe.htm#p16ayulwlsuw8vn10bkpsjtw1ldg) describing these options is available. | viya |
| V4_DEPLOYMENT_OPERATOR_NAMESPACE | Namespace where the SAS Viya Platform Deployment Operator should be installed  | string | "sasoperator" | false | Only applicable when V4_DEPLOYMENT_OPERATOR_SCOPE="cluster". | viya |
| V4_DEPLOYMENT_OPERATOR_CRB | Name of the ClusterRoleBinding resource that is needed by the SAS Viya Platform Deployment Operator | string | "sasoperator" | false | [Additional documentation](https://documentation.sas.com/?cdcId=itopscdc&cdcVersion=default&docsetId=dplyml0phy0dkr&docsetTarget=n137b56hwogd7in1onzys95awxqe.htm#p1arr91os91cg5n1tsmuamj6h10g) describing the resource is available. | viya |

**SAS Viya Platform Deployment Operator Notes:**

* Currently, the viya4-deployment project does not support using the SAS Viya Platform Deployment Operator in conjunction with a Long-Term Support: 2021.1 deployment that uses an alternate mirror repository (`V4_CFG_CR_URL`).

* In a scenario where you have multiple SAS Viya platform deployments managed by a single cluster-wide deployment operator, uninstalling one of the SAS Viya platform deployments does not remove the SAS Viya Deployment Operator from the cluster. However, during the uninstallation workflow, if no SAS Viya platform deployments that are managed by the cluster-wide deployment operator are detected, the SAS Viya Deployment Operator is also removed.

* If you are running this project using Ansible directly on your workstation, we require Docker to be installed and the executing user should be able to access it. This is required to use the sas-orchestration command. See [ansible usage](user/AnsibleUsage.md#Preparation).

* Using the sas-orchestration deploy command to perform a SAS Viya platform deployment is only applicable for SAS Viya 2022.12 and later. For previous releases, use the SAS Viya Platform Deployment Operator to perform your deployments.

## Cloud

| Name | Description | Type | Default | Required | Notes | Tasks |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| PROVIDER | Cloud provider | string | | true | [aws,azure,gcp,custom] | baseline, viya |
| CLUSTER_NAME | Name of the Kubernetes cluster | string | | true | | baseline, viya |
| NAMESPACE | Kubernetes namespace in which to deploy | string | | true | | baseline, viya |

### Authentication

| Name | Description | Type | Default | Required | Notes | Tasks |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| V4_CFG_CLOUD_SERVICE_ACCOUNT_NAME | Cloud service account | string | | false | See [Ansible Cloud Authentication](user/AnsibleCloudAuthentication.md) for more information. | viya |
| V4_CFG_CLOUD_SERVICE_ACCOUNT_AUTH | Full path to service account credentials file | string | | false | See [Ansible Cloud Authentication](user/AnsibleCloudAuthentication.md) for more information. | viya |
| V4_CFG_POSTGRES_CLOUD_SQL_PROXY_VERSION | Cloud SQL proxy image version tag | string | 1.38.0 | false | Optional override for GCP external postgres cloud-sql-proxy image tag. Final image format: `gcr.io/cloudsql-docker/gce-proxy:<version>`. | viya |

## Jump Server

Viya4-deployment uses the jump server to interact with the RWX filestore, which must be pre-mounted to `JUMP_SVR_RWX_FILESTORE_PATH` when `V4_CFG_MANAGE_STORAGE` is set to `true`.

| Name | Description | Type | Default | Required | Notes | Tasks |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| JUMP_SVR_HOST | IP address or FQDN for the jump server host | string | | true | | baseline, viya |
| JUMP_SVR_USER | SSH user to access the jump server host | string | | true | | baseline, viya |
| JUMP_SVR_PRIVATE_KEY | Path to the SSH user's private key to access the jump server host | string |  | true | | baseline, viya |
| JUMP_SVR_RWX_FILESTORE_PATH | Path on the jump server to the NFS mount | string | /viya-share | false | | viya |

## Storage

### Storage for AWS

When `V4_CFG_MANAGE_STORAGE` is set to `true`, viya4-deployment uses the [EBS CSI driver](#ebs-csi-driver) to create two elastic block storage based storage classes with the default names of `gp3-vol-mq` and `gp3-vol-pg`. The volume type for both storage classes defaults to `gp3`. For EKS clusters, RabbitMQ makes PVC requests to create block storage persistent volumes using the `gp3-vol-mq` storage class while Crunchy Postgres makes PVC requests to create block storage persistent volumes using the `gp3-vol-pg` storage class. Viya4-deployment also creates the `sas` storage class using the csi-driver-nfs Helm chart. If a jump server is used, viya4-deployment uses that server to create the folders for the `astores`, `bin`, `data` and `homes` RWX Filestore NFS paths that are outlined below in the [RWX Filestore](#rwx-filestore) section.

### Storage for Azure

By default, viya4-deployment uses the [Azure managed disks CSI driver](#azure-managed-disk-csi-driver) to create two Azure Disk–based storage classes with the default names of `managed-csi-premium-v2-mq` and `managed-csi-premium-v2-pg`. The disk SKU for both storage classes defaults to `PremiumV2_LRS`. For AKS clusters, RabbitMQ makes PVC requests to create block storage persistent volumes using the `managed-csi-premium-v2-mq` storage class while Crunchy Postgres makes PVC requests to create block storage persistent volumes using the `managed-csi-premium-v2-pg` storage class. To use a different StorageClass for RabbitMQ, set the `V4_CFG_RABBITMQ_STORAGECLASS` property to the name of the StorageClass to use. To use a different StorageClass for Crunchy Postgres, set the `V4_CFG_CRUNCHY_STORAGECLASS` property to the name of the StorageClass to use.

**NOTE**: The Azure managed disk CSI Driver can only be included at AKS cluster creation time. It is included in all AKS clusters by default, and any AKS clusters created with viya4-iac-azure will have the driver installed. If you did not use the viya4-iac-azure project to create your AKS cluster, ensure that you have enabled the Azure disk CSI driver prior to using this project or disable the creation of the StorageClasses.

viya4-deployment also creates the `sas` storage class using the csi-driver-nfs Helm chart. If a jump server is used, viya4-deployment uses that server to create the folders for the `astores`, `bin`, `data` and `homes` RWX Filestore NFS paths that are outlined below in the [RWX Filestore](#rwx-filestore) section.

### Storage for Google Cloud

By default, viya4-deployment uses the [GCP Persistent Disk CSI driver](#gcp-persistent-disk-csi-driver) to create two block storage based storage classes with the default names of `pd-ssd-mq` and `pd-ssd-pg`. The disk type for both storage classes defaults to `pd-ssd`. These StorageClasses provision **zonal** Persistent Disks (not Regional PDs). In multi-zone GKE deployments, zonal PDs are bound to the zone of the consuming pod and are not replicated across zones. If zone-redundant RWO block storage is required, set `V4_CFG_MANAGE_STORAGE` to `false` and pre-create your own StorageClasses with `replication-type: regional-pd`. Refer to the [GCP Regional Persistent Disk documentation](https://cloud.google.com/compute/docs/disks/regional-persistent-disk) for details. For GKE clusters, RabbitMQ makes PVC requests to create block storage persistent volumes using the `pd-ssd-mq` storage class while Crunchy Postgres makes PVC requests to create block storage persistent volumes using the `pd-ssd-pg` storage class. To use a different StorageClass for RabbitMQ, set the `V4_CFG_RABBITMQ_STORAGECLASS` property to the name of the StorageClass to use. To use a different StorageClass for Crunchy Postgres, set the `V4_CFG_CRUNCHY_STORAGECLASS` property to the name of the StorageClass to use.

viya4-deployment also creates the `sas` storage class using the csi-driver-nfs Helm chart. If a jump server is used, viya4-deployment uses that server to create the folders for the `astores`, `bin`, `data` and `homes` RWX Filestore NFS paths that are outlined below in the [RWX Filestore](#rwx-filestore) section.

### NFS Storage

> **⚠ Notice — CAS and Compute Storage Change**
>
> Starting with this release, DaC no longer injects direct NFS volume mounts into CAS and Compute pods. Instead, two PersistentVolumeClaims (`cas-data` and `cas-homes`) are created and mounted into those pods. This change is required for compliance with OpenShift restricted/restricted-v2 Security Context Constraints (SCC).
>
> **For fresh deployments:** No action is required. PVCs are created and mounted automatically.
>
> **For users who redeploy an existing SAS Viya instance using DaC** (note: redeployment is outside the officially supported scope of this project): The dynamically provisioned PVCs will be backed by a new NFS subdirectory, not the original `V4_CFG_RWX_FILESTORE_DATA_PATH` / `V4_CFG_RWX_FILESTORE_HOMES_PATH` paths. Back up your data before redeploying. See the [CAS and Compute storage change note](Troubleshooting.md#cas-and-compute-storage-change) and the [CAS/Compute Storage – NFS to PVC Migration guide](user/CASComputeStorageMigration.md) for details.

When `V4_CFG_MANAGE_STORAGE` is set to `true`, viya4-deployment creates NFS-based storage classes using the csi-driver-nfs Helm chart.

When `V4_CFG_MANAGE_STORAGE` is set to `false`, viya4-deployment does not create the `sas` or `pg-storage` storage classes for you. In addition, viya4-deployment does not create or manage the RWX Filestore NFS paths. Before you run the SAS Viya deployment, you must set the values for `V4_CFG_RWX_FILESTORE_DATA_PATH` and `V4_CFG_RWX_FILESTORE_HOMES_PATH` to specify existing NFS folder locations. CAS mounts PVC claims (not direct NFS pod mounts) and those claims request RWX storage from `V4_CFG_STORAGECLASS`. The viya4-deployment user can create the required NFS folders from the jump server before starting the deployment. Recommended attribute settings for each folder are as follows:
- **filemode**: `0777`
- **group**: the equivalent of `nogroup` for your operating system
- **owner**: `nobody`

| Name | Description | Type | Default | Required | Notes | Tasks |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| V4_CFG_MANAGE_STORAGE | Whether viya4-deployment should manage the StorageClass | bool | true | false | Set to false if you want to manage the StorageClass yourself. | all |
| V4_CFG_STORAGECLASS | StorageClass name | string | "sas" | false | When V4_CFG_MANAGE_STORAGE is false, set to the name of your preexisting StorageClass that supports ReadWriteMany. | baseline, viya |

#### RWX Filestore

| Name | Description | Type | Default | Required | Notes | Tasks |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| V4_CFG_RWX_FILESTORE_ENDPOINT | NFS IP address or host name | string | | false | | baseline, viya |
| V4_CFG_RWX_FILESTORE_PATH | NFS export path | string | /export | false | If using terraform.tfstate (viya4-iac-gcp), this value will be overridden by the path from the state file (typically /volumes for Filestore).| baseline, viya |
| V4_CFG_RWX_FILESTORE_DATA_PATH | NFS path to data directory | string | <V4_CFG_RWX_FILESTORE_PATH>/\<NAMESPACE>/data | false | | viya |
| V4_CFG_RWX_FILESTORE_HOMES_PATH | NFS path to homes directory | string | <V4_CFG_RWX_FILESTORE_PATH>/\<NAMESPACE>/homes | false | | viya |
| V4_CFG_CAS_DATA_PVC_NAME | CAS data PVC name | string | cas-data | false | PVC mounted to /mnt/viya-share/data in CAS controller pods. | viya |
| V4_CFG_CAS_HOMES_PVC_NAME | CAS homes PVC name | string | cas-homes | false | PVC mounted to V4_CFG_RWX_FILESTORE_HOMES_PATH in CAS controller pods. | viya |
| V4_CFG_CAS_DATA_PVC_SIZE | CAS data PVC request size | string | 100Gi | false | Storage request for V4_CFG_CAS_DATA_PVC_NAME. | viya |
| V4_CFG_CAS_HOMES_PVC_SIZE | CAS homes PVC request size | string | 100Gi | false | Storage request for V4_CFG_CAS_HOMES_PVC_NAME. | viya |

#### Azure

When V4_CFG_MANAGE_STORAGE is set to `true`, the `sas` storage class is created (Azure NetApp or NFS).

#### AWS

When V4_CFG_MANAGE_STORAGE is set to `true`, the efs-provisioner is deployed, and the `sas` storage class is created (EFS or NFS).

#### Google Cloud

When V4_CFG_MANAGE_STORAGE is set to `true`, the `sas` and `pg-storage` storage classes are created (Google Filestore or NFS).

## SAS Software Order

| Name | Description | Type | Default | Required | Notes | Tasks |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| V4_CFG_ORDER_NUMBER | SAS software order ID | string | | true | | viya |
| V4_CFG_CADENCE_NAME | Cadence name | string | lts | false | [stable,lts] | viya |
| V4_CFG_CADENCE_VERSION | Cadence version | string | "2022.09" | true | This value must be surrounded by quotation marks to accommodate the updated SAS Cadence Version format. If the value is not quoted the deployment will fail. | viya |
| V4_CFG_CADENCE_RELEASE | Cadence release | string |  | false | This value accepts a custom SAS Cadence release. It must be provided as a string enclosed in single quotes. (e.g. '20250909.1757454425315') | viya |
| V4_CFG_DEPLOYMENT_ASSETS | Path to pre-downloaded deployment assets | string | | false | Leave blank to download [deployment assets](https://documentation.sas.com/?cdcId=sasadmincdc&cdcVersion=default&docsetId=itopscon&docsetTarget=n08bpieatgmfd8n192cnnbqc7m5c.htm#n1x7yoeafv23xan1gew0gfipt9e9) | viya |
| V4_CFG_LICENSE | Path to pre-downloaded license file | string | | false| Leave blank to download the [license file](https://documentation.sas.com/?cdcId=sasadmincdc&cdcVersion=default&docsetId=itopscon&docsetTarget=n08bpieatgmfd8n192cnnbqc7m5c.htm#p1odbfo85cz4r5n1j2tzx9zz9sbi) | viya |
| V4_CFG_CERTS | Path to pre-downloaded certificates file | string | | false| Leave blank to download the [certificates file](https://documentation.sas.com/?cdcId=sasadmincdc&cdcVersion=default&docsetId=itopscon&docsetTarget=n08bpieatgmfd8n192cnnbqc7m5c.htm#n0pj0ewyle0gfkn1psri3kw5ghha) | viya |

## SAS API Access

| Name | Description | Type | Default | Required | Notes | Tasks |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| V4_CFG_APIM_CLIENT_ID | APIM Client ID | string | | true | [APIM credentials](https://developer.sas.com/rest-apis/mysas/docs/getting-started/authentication#obtain-client-credentials) can be obtained from the [SAS API Portal](https://apiportal.sas.com/get-started) | viya |
| V4_CFG_APIM_CLIENT_SECRET | APIM Client Secret | string | | true | [APIM credentials](https://developer.sas.com/rest-apis/mysas/docs/getting-started/authentication#obtain-client-credentials) can be obtained from the [SAS API Portal](https://apiportal.sas.com/get-started) | viya |
| V4_CFG_REPOSITORY_WAREHOUSE | Repository warehouse endpoint override | string | | false | Use `https://ses.sas.com` if your enterprise firewall or proxy blocks `ses.sas.download` due to certificate trust policies. This is passed as `--repository-warehouse` flag to the sas-orchestration container during deployment. | viya |

**SAS API Access Notes:**

* When creating an application in the SAS Viya Orders API portal, ensure you select the environment as **PROD(mysas)** to obtain the APIM credentials

## Container Registry Access

| Name | Description | Type | Default | Required | Notes | Tasks |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| V4_CFG_CR_USER | Container registry username | string | | false | By default, credentials are included in the downloaded deployment assets. | viya |
| V4_CFG_CR_PASSWORD | Container registry password | string | | false | By default, credentials are included in the downloaded deployment assets. | viya |
| V4_CFG_CR_URL | Container registry server | string | https://cr.sas.com | false | | viya |

## Ingress

| Name | Description | Type | Default | Required | Notes | Tasks |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| V4_CFG_INGRESS_TYPE | The ingress controller to deploy | string | "contour" | true | Possible values: "ingress", "contour", "envoy-gateway". The "contour" value deploys Contour as an Ingress API controller only; Contour is not supported as a Gateway API implementation. `envoy-gateway` enables a shared Gateway + ListenerSet routing flow using Envoy Gateway as the Gateway API implementation. | baseline, viya |
| V4_CFG_INGRESS_FQDN | FQDN to the ingress for SAS Vya installation | string | | true | | viya |
| V4_CFG_INGRESS_MODE | Whether to create a public or private Loadbalancer endpoint | string | "public" | false | Possible values: "public", "private". Setting this option to "private" adds options to the ingress controller that create a LoadBalancer with private IP address(es) only. | baseline |
| V4_CFG_AZURE_USE_ALLOWED_IP_RANGES | Use Azure NSG-based IP restrictions for ingress LoadBalancer Services | bool | false | false | Azure only. When enabled, converts the computed `LOADBALANCER_SOURCE_RANGES` list into the `service.beta.kubernetes.io/azure-allowed-ip-ranges` annotation and omits Kubernetes `loadBalancerSourceRanges` for Contour, ingress-nginx, and Envoy Gateway. Allows Azure IP ranges and service tags to coexist. Does not modify the source-range list. Ignored on non-Azure providers. | baseline |
| V4_CFG_ENABLE_IPV6 | Enable IPv6/dual-stack networking for ingress LoadBalancer | bool | false | false | When true on AWS, configures dualstack NLB annotations for ingress-nginx, Contour, and Envoy Gateway. Kubernetes will auto-detect the IP family from the cluster configuration. When true on Azure, configures dual-stack with ipFamilies ["IPv6", "IPv4"] and ipFamilyPolicy "PreferDualStack" for ingress-nginx and Contour, and an equivalent Service patch for Envoy Gateway (the EnvoyProxy resource has no native ipFamilies/ipFamilyPolicy field). Requires cluster with IPv6 enabled at creation time. Not supported on GCP. | baseline |
| V4_CFG_INSTALL_GATEWAY_API | Whether to install Gateway API CRDs | bool | auto (`true` when `V4_CFG_INGRESS_TYPE=envoy-gateway`) | false | Set explicitly to override auto-default behavior. | baseline |
| V4_CFG_INSTALL_ENVOY_GATEWAY | Whether to install Envoy Gateway | bool | auto (`true` when `V4_CFG_INGRESS_TYPE=envoy-gateway`) | false | Set explicitly to override auto-default behavior. | baseline |
| V4_CFG_BASELINE_CREATE_BOOTSTRAP_GATEWAY | Whether baseline should create a cluster-side bootstrap Gateway | bool | true | false | Baseline-driven Gateway creation for clusters where Viya may be deployed separately/manual. Useful for cluster-side Gateway creation (`envoy-gateway-system` / `k8s-gw`) before Viya HTTPRoutes are generated. | baseline |
| V4_CFG_BASELINE_GATEWAY_NAMESPACE | Namespace for baseline bootstrap Gateway | string | envoy-gateway-system | false | Used when `V4_CFG_BASELINE_CREATE_BOOTSTRAP_GATEWAY=true`. | baseline |
| V4_CFG_BASELINE_GATEWAY_NAME | Name of baseline bootstrap Gateway | string | k8s-gw | false | Used when `V4_CFG_BASELINE_CREATE_BOOTSTRAP_GATEWAY=true`. | baseline |
| V4_CFG_BASELINE_GATEWAY_ENABLE_HTTP_LISTENER | Whether baseline bootstrap Gateway includes HTTP:80 when TLS is enabled | bool | true | false | If true and TLS enabled, baseline bootstrap Gateway includes both 80 and 443 listeners. | baseline |
| V4_CFG_GENERATE_GATEWAY_API_RESOURCES | Whether to generate Gateway and HTTPRoute resources for Viya | bool | auto (`true` when `V4_CFG_INGRESS_TYPE=envoy-gateway`) | false | Set explicitly to override auto-default behavior. Requires `V4_CFG_VIYA_HTTPROUTE_BACKEND_SERVICE` when explicit multi-route/auto-discovery is not used. | viya |
| V4_CFG_VIYA_GATEWAY_NAME | Gateway resource name for Viya traffic | string | sas-viya-gateway | false | Used only when V4_CFG_GENERATE_GATEWAY_API_RESOURCES=true. | viya |
| V4_CFG_VIYA_GATEWAY_CLASS_NAME | GatewayClass name used by Viya Gateway resource | string | envoy | false | Used only when V4_CFG_GENERATE_GATEWAY_API_RESOURCES=true. | viya |
| V4_CFG_VIYA_GATEWAY_NAMESPACE | Namespace where the Gateway resource is created | string | `{{ NAMESPACE }}` | false | Set to a dedicated namespace (for example `envoy-gateway-system` when using the shared cluster-side Gateway) to separate Gateway ownership from the Viya namespace. | baseline, viya |
| V4_CFG_VIYA_GATEWAY_ENABLE_HTTP_LISTENER | Whether to add HTTP port 80 listener when TLS is enabled | bool | false | false | When `true`, Gateway includes both HTTP:80 and HTTPS:443 listeners; HTTPRoute attaches to both listeners. | viya |
| V4_CFG_VIYA_LISTENERSET_NAME | ListenerSet name used for `envoy-gateway` routing | string | `{{ NAMESPACE }}-listeners` | false | Used when `V4_CFG_INGRESS_TYPE=envoy-gateway` to parent all generated HTTPRoutes through a namespace-local ListenerSet attached to the shared Gateway. | viya |
| V4_CFG_VIYA_HTTPROUTE_NAME | HTTPRoute resource name for Viya traffic | string | sas-viya-httproute | false | Used only when V4_CFG_GENERATE_GATEWAY_API_RESOURCES=true. | viya |
| V4_CFG_VIYA_HTTPROUTE_BACKEND_SERVICE | Backend service name referenced by Viya HTTPRoute | string | | false | Required when V4_CFG_GENERATE_GATEWAY_API_RESOURCES=true. | viya |
| V4_CFG_VIYA_HTTPROUTE_BACKEND_PORT | Backend service port referenced by Viya HTTPRoute | int | 80 | false | Used only when V4_CFG_GENERATE_GATEWAY_API_RESOURCES=true. | viya |
| V4_CFG_VIYA_HTTPROUTES | List of HTTPRoute definitions for multi-service routing | list[object] | [] | false | When set, one HTTPRoute is generated per list item. Item fields: `name`, `namespace`, `hostnames`, `path`, `backend_service`, `backend_port`, `section_name`. If omitted, the single-route variables are used. | viya |
| V4_CFG_VIYA_HTTPROUTE_AUTO_DISCOVER | Auto-generate HTTPRoutes from all Viya Ingress resources in `NAMESPACE` | bool | false | false | Baseline can provide Gateway; after Viya is deployed, set this to generate routes for all discovered ingress paths without manually listing each route. | viya |

### Azure Allowed IP Ranges

By default, viya4-deployment configures ingress LoadBalancer source restrictions using Kubernetes `loadBalancerSourceRanges`.

For Azure deployments, you can instead configure Azure-managed Network Security Group (NSG) rules using:

```yaml
V4_CFG_AZURE_USE_ALLOWED_IP_RANGES: true
```

When enabled, the baseline converts the existing computed `LOADBALANCER_SOURCE_RANGES` list into the comma-separated annotation:

```yaml
service.beta.kubernetes.io/azure-allowed-ip-ranges: "10.244.0.0/16,172.200.83.118/32"
```

The Kubernetes `loadBalancerSourceRanges` field is omitted from the ingress Service configuration.

This enables Azure IP-range restrictions to coexist with the `azure-allowed-service-tags` annotation, when configured.

The feature applies to Contour, ingress-nginx, and Envoy Gateway. It is ignored on other Kubernetes providers.

The default is `false`, preserving existing behavior.

The option does not modify the existing `LOADBALANCER_SOURCE_RANGES` list.

## Load Balancer

| Name | <div style="width:150px">Description</div> | Type | Default | Required | Notes | Tasks |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| V4_CFG_AWS_LB_SUBNETS | The AWS subnets and by association the AWS availability zones to deploy the load balancing service to. This variable sets an ingress-nginx annotation which interacts with the [Cloud Controller Manager](https://kubernetes.io/docs/tasks/administer-cluster/developing-cloud-controller-manager/) to set the subnets used by the AWS load balancer. Specifying a subnet value or values for this variable takes precedence over the Subnet Discovery method described in [AWS docs](https://docs.aws.amazon.com/eks/latest/userguide/network-load-balancing.html) that relies on the tags applied to AWS subnets documented in scenario 2 of this [table.](https://github.com/sassoftware/viya4-iac-aws/blob/main/docs/user/BYOnetwork.md#supported-scenarios-and-requirements-for-using-existing-network-resources) This variable can be set with [BYO network scenarios 0-3](https://github.com/sassoftware/viya4-iac-aws/blob/main/docs/user/BYOnetwork.md#supported-scenarios-and-requirements-for-using-existing-network-resources). | string | | false | The value is either a comma separated list of subnet IDs, or a comma separated list of subnet names. Does not affect the subnets used for load balancers enabled with  `V4_CFG_CAS_ENABLE_LOADBALANCER`, `V4_CFG_CONNECT_ENABLE_LOADBALANCER`, or `V4_CFG_CONSUL_ENABLE_LOADBALANCER`. | baseline |

## TLS

The SAS Viya platform supports two certificate generators: cert-manager and openssl.

| Name | Description | Type | Default | Required | Notes | Tasks |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| V4_CFG_TLS_GENERATOR | Which SAS-provided tool to use for certificate generation | string | openssl | false | Supported values: [`cert-manager`,`openssl`]. If set to `cert-manager`, `cert-manager` will be installed during baselining. **On AWS, setting this to `cert-manager` is only supported for IPv4 clusters.** IPv6/dual-stack AWS clusters (`V4_CFG_ENABLE_IPV6: true`) already have cert-manager installed into the `kube-system` namespace by the IaC/Terraform provisioning process; installing a second cert-manager Helm release will fail with a Helm ownership conflict. For IPv6 AWS clusters, use `V4_CFG_TLS_GENERATOR: openssl` instead. When `V4_CFG_TLS_GENERATOR: cert-manager` is combined with `V4_CFG_INSTALL_GATEWAY_API: true` (for example with `V4_CFG_INGRESS_TYPE: envoy-gateway`), cert-manager is automatically installed with `--enable-gateway-api`, `--enable-gateway-api-listenerset`, and `--feature-gates=ListenerSets=true` so its gateway-shim controller can watch Gateway API resources and provision certificates (including provisional self-signed certificates) for Gateway/ListenerSet listeners. See [GatewayAPI.md](user/GatewayAPI.md#cert-manager-integration). | baseline, viya |
| V4_CFG_TLS_MODE | Which TLS mode to configure | string | front-door | false | Supported values: [`full-stack`,`front-door`,`disabled.`] When deploying full-stack you must set V4_CFG_TLS_TRUSTED_CA_CERTS to trust external postgres server ca. | all |
| V4_CFG_TLS_CERT | Path to ingress certificate file | string | | false | If specified, used instead of cert-manager issued certificates | viya |
| V4_CFG_TLS_KEY | Path to ingress key file | string | | false | Required when V4_CFG_TLS_CERT is specified | viya |
| V4_CFG_TLS_TRUSTED_CA_CERTS | Path to directory containing only PEM-encoded trusted CA certificate files | string | | false | Required when using an external database if TLS is enabled and the deployment target is an IaC-created AWS or open source Kubernetes cluster. See the [Trusted CA Certs](user/TrustedCACerts.md) document for information about AWS and open source Kubernetes certificates. Required when V4_CFG_TLS_CERT is specified. Must include all the CAs in the trust chain for V4_CFG_TLS_CERT. Can be used with or without V4_CFG_TLS_CERT to specify any additional trusted CAs.  | viya |
| V4_CFG_TLS_DURATION | Certificate time to expiry in hours | int | 17531 | false | See the note below. | viya |
| V4_CFG_TLS_ADDITIONAL_SAN_DNS | A space-separated list of additional SAN DNS entries to add to generated certificates. | string | | false | See the note below.  | viya |
| V4_CFG_TLS_ADDITIONAL_SAN_IP | A space-separated list of additional SAN IP addresses to add to generated certificates. | string | | false | See the note below.  | viya |

**Notes:**

*Values can be used to configure the TLS certificate generator when V4_CFG_TLS_MODE is not set to `disabled` and one of the following conditions is met:*
  - V4_CFG_TLS_GENERATOR is set to `cert-manager` and no V4_CFG_TLS_CERT/V4_CFG_TLS_KEY are defined
  - V4_CFG_TLS_GENERATOR is set to `openssl` and no V4_CFG_TLS_CERT/V4_CFG_TLS_KEY are defined

## PostgreSQL

PostgreSQL servers can be defined using the POSTGRES_SERVERS variable, which is a map of objects. The variable has the following format:

```bash
V4_CFG_POSTGRES_SERVERS:
  default:
    ...
  other_server:
    ...
  ...
```
Several SAS Viya platform offerings require a second internal Postgres instance referred to as SAS Common Data Store or CDS PostgreSQL. See details [here](https://documentation.sas.com/?cdcId=itopscdc&cdcVersion=default&docsetId=dplyml0phy0dkr&docsetTarget=n08u2yg8tdkb4jn18u8zsi6yfv3d.htm#p0wkxxi9s38zbzn19ukjjaxsc0kl). The list of software offerings that include CDS PostgreSQL is located at [SAS Common Data Store Requirements (for SAS Planning and Retail Offerings)](https://documentation.sas.com/?cdcId=sasadmincdc&cdcVersion=default&docsetId=itopssr&docsetTarget=p05lfgkwib3zxbn1t6nyihexp12n.htm#n03wzanutmc6gon1val5fykas9aa) in System Requirements for the SAS Viya platform. To deploy and configure a CDS PostgreSQL instance in addition to the default internal platform Postgres instance, specify "cds-postgres" for your second Postgres instance as shown in the example below:

**Note**: Starting with 2024.06, the SharedServices database is not created automatically during the initial deployment of the SAS Viya platform. Instead, you must manually create it before you start the SAS Viya platform deployment.
Please refer to [this section](https://github.com/sassoftware/viya4-deployment/blob/main/docs/user/PostgreSQL.md##202406-sharedservices-database-updated-behavior
) in the PostgreSQL.md documentation



```bash
V4_CFG_POSTGRES_SERVERS:
  default:
    internal: true
    ...
  cds-postgres:
    internal: true
    ...
  ...
```

**NOTE**: Below is the list of parameters each database element can contain.

| Name | Description | Type | Default | Required | Notes | Tasks |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| internal | Whether the database is internal or external | bool | | true | All servers must either be internal or all must be external | viya |
| database | Database name | string | Database server role | false | Default database name for default server is SharedServices | viya |
| admin | External postgres username | string | | false | Required for external postgres servers | viya |
| password | External postgres password | string | | false | Required for external postgres servers | viya |
| fqdn | External postgres ip/fqdn | string | | false | Required for external postgres servers | viya |
| server_port | External postgres port | string | 5432 | false | | viya |
| ssl_enforcement_enabled | Require ssl connection to external postgres | bool | | false | Required for external postgres servers. Ignored on Google Cloud when using cloud sql | viya |
| connection_name | External postgres database connection name | string | | false | Required for using cloud-sql-proxy on Google Cloud. See [ansible cloud authentication](user/AnsibleCloudAuthentication.md) | viya |
| service_account | External service account for postgres connectivity | string | | false | Required for using cloud-sql-proxy on Google Cloud. See [ansible cloud authentication](user/AnsibleCloudAuthentication.md) | viya |
| postgres_pvc_storage_size | Size of the internal postgreSQL PVCs | string | 128Gi | false |This value can be changed but not decreased after the initial deployment. Supported for cadence versions 2022.10 and later. Only for internal databases.| viya |
| backrest_pvc_storage_size | Size of the internal pgBackrest PVCs | string | 128Gi | false | This value can be changed but not decreased after the initial deployment. Supported for cadence versions 2022.10 and later. Only for internal databases.| viya |
| postgres_pvc_access_mode | Access mode for the PostgreSQL PVCs | string | ReadWriteOnce | false | Supported values: [`ReadWriteOnce`,`ReadWriteMany`]. This value cannot be changed after the initial deployment. Supported for cadence versions 2022.10 and later. Only for internal databases.| viya |
| backrest_pvc_access_mode | Access mode for the pgBackrest PVCs | string | ReadWriteOnce | false | Supported values: [`ReadWriteOnce`,`ReadWriteMany`]. This value cannot be changed after the initial deployment. Supported for cadence versions 2022.10 and later. Only for internal databases.| viya |
| postgres_storage_class | Storage class for the PostgreSQL PVCs | string | pg-storage | false |This value cannot be changed after the initial deployment. Supported for cadence versions 2022.10 and later. Only for internal databases. When `V4_CFG_MANAGE_STORAGE` is set to `true`, a storage class named `pg-storage` is created and is configured as the default storageClass. If `V4_CFG_MANAGE_STORAGE` is set to false, specify the name of an existing storage class for the value. | viya |
| backrest_storage_class | Storage class for the pgBackrest PVCs | string | pg-storage | false |This value cannot be changed after the initial deployment. Supported for cadence versions 2022.10 and later. Only for internal databases. When `V4_CFG_MANAGE_STORAGE` is set to `true`, a storage class named `pg-storage` is created and is configured as the default storageClass. If `V4_CFG_MANAGE_STORAGE` is set to false, specify the name of an existing storage class for the value. | viya |


**NOTE**: The `default` element is always required. This will be the default server.

Examples:

```bash
# Internal server
V4_CFG_POSTGRES_SERVERS:
  default:
    internal: true
    postgres_pvc_storage_size: 10Gi
    postgres_pvc_access_mode: ReadWriteOnce
    postgres_storage_class: pg-storage
    backrest_storage_class: pg-storage


# External servers
V4_CFG_POSTGRES_SERVERS:
  default:
    internal: false
    admin: pgadmin
    password: "password"
    fqdn: mydbserver.local
    server_port: 5432
    ssl_enforcement_enabled: true
    database: SharedServices
  other_db:
    internal: false
    admin: pgadmin
    password: "password"
    fqdn: 10.10.10.10
    server_port: 5432
    ssl_enforcement_enabled: true
    database: OtherDB
```

## CAS

| Name | Description | Type | Default | Required | Notes | Tasks |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| V4_CFG_CAS_RAM | Amount of RAM to allocate to per CAS node | string | | false | Numeric value followed by the units, such as 32Gi for 32 gibibytes. In Kubernetes, the unit is Gi. Leave empty to enable auto-resource assignment. | viya |
| V4_CFG_CAS_CORES | Amount of CPU cores to allocate per CAS node | string | | false | Either a whole number, representing that number of cores, or a number followed by m, indicating that number of milli-cores. Leave empty to enable auto-resource assignment. | viya |
| V4_CFG_CAS_WORKER_COUNT | Number of CAS workers | int | 1 | false | Setting to more than one triggers MPP CAS deployment. | viya |
| V4_CFG_CAS_ENABLE_BACKUP_CONTROLLER | Enable backup CAS controller | bool | false | false | | viya |
| V4_CFG_CAS_ENABLE_LOADBALANCER | Set up LoadBalancer to access CAS binary ports | bool | false | false | | viya |
| V4_CFG_CAS_ENABLE_AUTO_RESTART | Include a transformer so that the CAS servers will automatically restart during version updates performed by the SAS Viya Deployment Operator. | bool | true | false | This variable will not be applicable if you are not using the SAS Viya Deployment Operator by setting `V4_DEPLOYMENT_OPERATOR_ENABLED` to "false". See the [SAS Viya Platform Operations documentation](https://documentation.sas.com/?cdcId=itopscdc&cdcVersion=default&docsetId=dplyml0phy0dkr&docsetTarget=n08u2yg8tdkb4jn18u8zsi6yfv3d.htm#p1mtzb2zsvv581n1gpmwds3urbon) for additional information. | viya |
| V4_CFG_ENABLE_CAS | Enable CAS Server deployment | bool | true | false | Set to `false` for programming-only deployments without CAS Server. When disabled, a shutdown transformer is applied to scale down CAS pods to zero while keeping CAS Operator and Control components deployed. | viya |

## CONNECT

| Name | Description | Type | Default | Required | Notes | Tasks |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| V4_CFG_CONNECT_ENABLE_LOADBALANCER | Set up LoadBalancer to access SAS/CONNECT | bool | false | false | | viya |
| V4_CFG_CONNECT_FQDN | FQDN that is assigned to access SAS/CONNECT | string | | false | Required when V4_CFG_TLS_MODE is not disabled and cert-manager is used to issue TLS certificates. This FQDN is added to the SAN DNS list of the issued certificates. | viya |

## Workload Orchestrator

| Name | Description | Type | Default | Required | Notes | Tasks |
| :--- |------------:| ---: | ---: | ---: | ---: | ---: |
| V4_WORKLOAD_ORCHESTRATOR_ENABLED | Enables the [SAS Workload Orchestrator](https://documentation.sas.com/?cdcId=itopscdc&cdcVersion=default&docsetId=dplyml0phy0dkr&docsetTarget=n08u2yg8tdkb4jn18u8zsi6yfv3d.htm#p1vo217m7ffso5n11vxwsyycw4tg) service and configures the required ClusterRole and ClusterRoleBinding used by the daemon. Setting this to false will disable SAS Workload Orchestrator service entirely | bool | true | false | This flag is only applicable for cadences 2023.08 and newer, this flag will perform no action on older cadences. | viya |

The SAS Workload Orchestrator Service is used to manage workload started on demand through the launcher service. As of cadence 2023.08 this feature is now deployed by default. The SAS Workload Orchestrator daemons require information about resources on the nodes that can be used to run jobs. In order to obtain accurate resource information, it requires a ClusterRole and a ClusterRoleBinding to the SAS Workload Orchestrator service account which will be automatically configured by this project if you set `V4_WORKLOAD_ORCHESTRATOR_ENABLED` to true. 

Additional documentation for the SAS Workload Orchestrator Service can be found here in the [SAS Viya Platform Operations documentation](https://documentation.sas.com/?cdcId=itopscdc&cdcVersion=default&docsetId=dplyml0phy0dkr&docsetTarget=n08u2yg8tdkb4jn18u8zsi6yfv3d.htm#p1vo217m7ffso5n11vxwsyycw4tg). 

## Miscellaneous

| Name | Description | Type | Default | Required | Notes | Tasks |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| V4_CFG_CLUSTER_NODE_POOL_MODE | The mode of cluster node pool to use | string | "standard" | false | [standard, minimal] | viya |
| V4_CFG_EMBEDDED_LDAP_ENABLE | Deploy OpenLDAP in the namespace for authentication | bool | false | false | [Openldap Config](../roles/vdm/templates/generators/openldap-bootstrap-config.yaml). If you do not set this value to true, you must set `V4_CFG_SITEDEFAULT` to point to a sitedefault file which contains values applicable for your authentication configuration. | viya |
| V4_CFG_CONSUL_ENABLE_LOADBALANCER | Set up LoadBalancer to access the Consul user interface | bool | false | false | Consul UI port is 8500. | viya |
| V4_CFG_ELASTICSEARCH_ENABLE | Enable search with Open Distro for ElasticSearch | bool | true | false | When deploying LTS earlier than 2020.1 or Stable earlier than 2020.1.2, set to false. | viya |
| V4_CFG_VIYA_START_SCHEDULE | Configure your SAS Viya platform deployment to start on specific schedules | string |  | false | This variable accepts [CronJob schedule expressions](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/#cron-schedule-syntax) to create your Viya start job schedule. See note below. | viya |
| V4_CFG_VIYA_STOP_SCHEDULE | Configure your SAS Viya platform deployment to stop on specific schedules | string |  | false | This variable accepts [CronJob schedule expressions](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/#cron-schedule-syntax) to create your Viya stop job schedule. See note below. | viya |

Notes:
  - With the two Viya scheduling variables, `V4_CFG_VIYA_START_SCHEDULE` and `V4_CFG_VIYA_STOP_SCHEDULE`. If you define one and not the other, it will result in a suspended cronjob for the variable that was not defined.
    - For example, defining `V4_CFG_VIYA_STOP_SCHEDULE` and not `V4_CFG_VIYA_START_SCHEDULE` will result in a Viya stop job that runs on a schedule and a suspended Viya start job that you will be able to manually trigger.
  - Defining both `V4_CFG_VIYA_START_SCHEDULE` and `V4_CFG_VIYA_STOP_SCHEDULE` will result in a non-suspended Viya start and stop job that runs on the schedule you defined.

## Multi-Zone Pod Distribution

**Important**: `V4_CFG_MULTI_ZONE_ENABLED` acts as a master switch - ALL individual service flags (V4_CFG_MULTI_ZONE_*_ENABLED) are ignored unless this is set to `true`.

| Name | Description | Type | Default | Required | Notes | Tasks |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| V4_CFG_MULTI_ZONE_ENABLED | Enable multi-zone pod distribution for StatefulSets and the Contour ingress controller | bool | false | false | Adds topology spread constraints and node affinity to prevent StatefulSet pods from co-locating in same zone during zone failures. Also enables Contour multi-zone HA when `V4_CFG_MULTI_ZONE_CONTOUR_ENABLED` is true. **Note**: Internal PostgreSQL is NOT supported for multi-zone - you must use external PostgreSQL (see PostgreSQL section above). | viya, baseline |
| V4_CFG_MULTI_ZONE_RABBITMQ_ENABLED | Enable multi-zone distribution for RabbitMQ StatefulSet | bool | true | false | Ensures RabbitMQ pods are distributed across zones with nodepool restrictions to maintain quorum during zone failures | viya |
| V4_CFG_MULTI_ZONE_CONSUL_ENABLED | Enable multi-zone distribution for Consul StatefulSet | bool | true | false | Ensures Consul pods are distributed across zones for service discovery high availability | viya |
| V4_CFG_MULTI_ZONE_VAULT_ENABLED | Enable multi-zone distribution for SAS Vault Server StatefulSet | bool | true | false | Ensures SAS Vault Server pods are distributed across zones to maintain leader/follower quorum during zone failures | viya |
| V4_CFG_MULTI_ZONE_REDIS_ENABLED | Enable multi-zone distribution for Redis StatefulSet | bool | true | false | Ensures Redis pods are distributed across zones for caching and session store availability | viya |
| V4_CFG_MULTI_ZONE_OPENDISTRO_ENABLED | Enable multi-zone distribution for OpenDistro/OpenSearch StatefulSets | bool | true | false | Ensures OpenDistro/OpenSearch pods are distributed across zones for search and logging availability | viya |
| V4_CFG_MULTI_ZONE_WORKLOAD_ORCHESTRATOR_ENABLED | Enable multi-zone distribution for Workload Orchestrator StatefulSet | bool | true | false | Ensures Workload Orchestrator pods are distributed across zones for job scheduling availability | viya |
| V4_CFG_MULTI_ZONE_DATA_AGENT_ENABLED | Enable multi-zone distribution for Data Agent Server StatefulSet | bool | true | false | Ensures Data Agent Server pods are distributed across zones for data services availability | viya |
| V4_CFG_MULTI_ZONE_STATELESS_ENABLED | Enable multi-zone distribution for stateless services (Deployments) | bool | true | false | Enables zone distribution for SAS Viya Deployment resources when combined with HA mode. Requires V4_CFG_HA_ENABLED: true | viya |
| V4_CFG_MULTI_ZONE_CONTOUR_ENABLED | Enable multi-zone HA distribution for the Contour ingress controller | bool | true | false | When `V4_CFG_MULTI_ZONE_ENABLED` is true, sets Contour controller `replicaCount` to match detected zone count (minimum 2) and applies `topologySpreadConstraints` and pod anti-affinity to distribute Contour pods across availability zones. Envoy runs as a DaemonSet and includes a default toleration for `workload.sas.com/class:NoSchedule` to run on DaC-managed node classes. | baseline |
| V4_CFG_MULTI_ZONE_ENVOY_GATEWAY_ENABLED | Enable multi-zone HA distribution for the Envoy Gateway data plane | bool | true | false | When `V4_CFG_MULTI_ZONE_ENABLED` is true and `V4_CFG_INGRESS_TYPE` is `envoy-gateway`, sets `EnvoyProxy.spec.provider.kubernetes.envoyDeployment.replicas` to match detected zone count (minimum 2) and applies `topologySpreadConstraints` across `topology.kubernetes.io/zone` and `kubernetes.io/hostname` so Envoy data-plane pods don't concentrate in a single zone. | baseline |
| V4_CFG_STATEFUL_NODEPOOL_RESTRICTION | Restrict StatefulSets to dedicated stateful nodepools | bool | false | false | Adds node affinity to ensure StatefulSets only run on nodes with the specified stateful nodepool label. | viya |
| V4_CFG_STATEFUL_NODEPOOL_LABEL | Label key for identifying stateful nodepool nodes | string | workload.sas.com/class | false | Configures the node label used for nodepool affinity. Common values: `workload.sas.com/class` (modern) or `agentpool` (legacy AKS) | viya |
| V4_CFG_SINGLE_ZONE_FALLBACK | Apply relaxed constraints for single-zone clusters | bool | true | false | When enabled, uses relaxed scheduling constraints for single-zone deployments to prevent scheduling failures | viya |

**Expected Results**:
- StatefulSet replicas distributed across different availability zones
- All StatefulSet pods restricted to stateful nodepool only
- Zone failure protection - single zone outage won't cause StatefulSet quorum loss
- Compatible with both single-zone and multi-zone cluster deployments

**Example Multi-Zone Distribution**:
```
RabbitMQ (3 replicas):
├── sas-rabbitmq-server-0 → stateful-node-1 → zone-1
├── sas-rabbitmq-server-1 → stateful-node-2 → zone-2  
└── sas-rabbitmq-server-2 → stateful-node-3 → zone-3
```

This configuration ensures:
- No StatefulSet quorum loss during zone failures in multi-zone clusters
- No scheduling failures in single-zone deployments
- Optimal resource distribution based on cluster topology
- Supports AKS, EKS, and GKE clusters

## High Availability (HA) for Stateless Services

| Name | Description | Type | Default | Required | Notes | Tasks |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| V4_CFG_HA_ENABLED | Enable High Availability mode for stateless microservices | bool | false | false | Applies the SAS-provided HA transformer (`sas-bases/overlays/scaling/ha/enable-ha-transformer.yaml`) to enable ha for stateless services. Cannot be used with `V4_CFG_CLUSTER_NODE_POOL_MODE: minimal`. See [SAS Viya Platform Operations documentation](https://go.documentation.sas.com/doc/en/itopscdc/v_076/dplyml0phy0dkr/n08u2yg8tdkb4jn18u8zsi6yfv3d.htm#n14iqy05lb736yn1e01m2hmzu1xr) for details on HA configuration. | viya |

**Important Notes**:
- **Stateful Services**: Stateful services (PostgreSQL, RabbitMQ, Consul, Redis, OpenSearch) are deployed with HA enabled by default at initial deployment
- **CAS and OpenSearch**: CAS and OpenSearch require additional configuration beyond this setting. See the SAS documentation for OpenSearch HA topology configuration
- **Resource Requirements**: Enabling HA significantly increases CPU and memory requirements as it adds redundant replicas for stateless microservices
- **Incompatible with Minimal Mode**: Cannot be enabled when `V4_CFG_CLUSTER_NODE_POOL_MODE: minimal` is set
- **Multi-Zone Recommendation**: For production HA deployments, consider enabling both `V4_CFG_HA_ENABLED: true` and `V4_CFG_MULTI_ZONE_ENABLED: true` to ensure both replica redundancy and zone distribution

**Example HA Configuration**:
```yaml
# Enable High Availability for stateless services
V4_CFG_HA_ENABLED: true

# Recommended: Combine with multi-zone distribution for production
V4_CFG_MULTI_ZONE_ENABLED: true
V4_CFG_STATEFUL_NODEPOOL_RESTRICTION: true
```

**Expected Results**:
- Increased replica counts for stateless microservices (typically 2-3 replicas per service)
- Enhanced resilience to pod and node failures
- Ability to perform rolling updates with zero downtime
- Compatible with ingress-nginx, cert-manager, and other third-party dependencies

**Additional Considerations**:
- Your SAS Viya platform may depend on third-party software (ingress-nginx, SAS Viya Platform Monitoring) that should also be configured for HA
- Review node taints and tolerations to ensure third-party software can schedule alongside SAS workloads
- Consider dedicating nodes or adding tolerations to third-party software for optimal availability

## Third-Party Tools

### Cert-manager

| Name | Description | Type | Default | Required | Notes | Tasks |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| CERT_MANAGER_NAMESPACE | cert-manager Helm installation namespace | string | cert-manager | false | | baseline |
| CERT_MANAGER_CHART_URL | cert-manager Helm chart URL | string | https://charts.jetstack.io/ | false | | baseline |
| CERT_MANAGER_CHART_NAME| cert-manager Helm chart name | string | cert-manager| false | | baseline |
| CERT_MANAGER_CHART_VERSION | cert-manager Helm chart version | string | 1.21.0 | false | | baseline |
| CERT_MANAGER_CONFIG | cert-manager Helm values | string | See [this file](../roles/baseline/defaults/main.yml) for more information. | false | | baseline |

Notes:
  - cert-manager will only be installed if `V4_CFG_TLS_GENERATOR` is set to "cert-manager"
  - On AWS, `V4_CFG_TLS_GENERATOR: cert-manager` is only supported for IPv4 clusters. On IPv6/dual-stack AWS clusters (`V4_CFG_ENABLE_IPV6: true`), the IaC/Terraform provisioning process already installs cert-manager into the `kube-system` namespace, so this role's own cert-manager install will fail with a Helm ownership conflict (e.g. `ClusterRole "cert-manager-cainjector" ... exists and cannot be imported into the current release`). Use `V4_CFG_TLS_GENERATOR: openssl` for IPv6 AWS clusters instead.

### Cluster Autoscaler

Cluster-autoscaler is currently only used for AWS EKS clusters. Google GKE and Azure AKS already have autoscaling features enabled by default.

| Name | Description | Type | Default | Required | Notes | Tasks |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| CLUSTER_AUTOSCALER_ENABLED | Whether to deploy cluster-autoscaler | bool | true | false | | baseline |
| CLUSTER_AUTOSCALER_CHART_URL | Cluster-autoscaler Helm chart URL | string | See [this document](https://github.com/kubernetes/autoscaler/tree/master/charts) for more information. | false | | baseline |
| CLUSTER_AUTOSCALER_CHART_NAME| Cluster-autoscaler Helm chart name | string | cluster-autoscaler | false | | baseline |
| CLUSTER_AUTOSCALER_CHART_VERSION | Cluster-autoscaler Helm chart version | string | 9.58.0 | false | Version `9.58.0` is a stable 9.x Helm chart that can be used for Kubernetes clusters whose version is >= 1.34. For Kubernetes clusters whose version is <= 1.33 please set this variable to avoid errors. See [Artifact Hub](https://artifacthub.io/packages/helm/cluster-autoscaler/cluster-autoscaler) to determine application version. | baseline |
| CLUSTER_AUTOSCALER_CONFIG | Cluster-autoscaler Helm values | string | See [this file](../roles/baseline/defaults/main.yml) for more information. | false | | baseline |
| CLUSTER_AUTOSCALER_ACCOUNT | Cluster autoscaler AWS role ARN | string | | false | Required to enable cluster-autoscaler on AWS | baseline |
| CLUSTER_AUTOSCALER_LOCATION |AWS region where Kubernetes cluster is running | string | us-east-1 | false | | baseline |

**Cluster Autoscaler Notes:**

If you used [viya4-iac-aws:5.6.0](https://github.com/sassoftware/viya4-iac-aws/releases) or newer to create your infrastructure, a cluster autoscaler account should have been created for you with a policy that is compatible with both our default versions for the `CLUSTER_AUTOSCALER_CHART_VERSION` variable. If you choose an alternative version ensure that your autoscaler account has a policy that matches the recommendation from the [kubernetes/autoscaler documentation](https://github.com/kubernetes/autoscaler/blob/master/cluster-autoscaler/cloudprovider/aws/README.md#iam-policy). This note is only applicable for EKS clusters.

### Contour

Contour is an open source ingress controller that provides dynamic configuration updates. Contour support is available starting with the 2026.02 cadence release.

**Note**: Contour supports both the Kubernetes Ingress API and the Gateway API. In viya4-deployment, the contour option configures Contour as a Kubernetes Ingress API implementation. Gateway API deployments use the envoy-gateway option, which deploys Envoy Gateway as the Gateway API implementation supported by viya4-deployment.

When `V4_CFG_MULTI_ZONE_ENABLED` is `true` and `V4_CFG_MULTI_ZONE_CONTOUR_ENABLED` is `true` (the default), DaC automatically configures the Contour controller Deployment for multi-zone high availability by setting `replicaCount` to the detected zone count (minimum `2`), adding `topologySpreadConstraints` across `topology.kubernetes.io/zone` and `kubernetes.io/hostname`, and adding preferred pod anti-affinity. Envoy defaults to a DaemonSet and includes a default toleration for `workload.sas.com/class:NoSchedule`, allowing it to run on DaC-managed node classes across zones. If `V4_CFG_CONTOUR_ENVOY_KIND` is set to `deployment`, Envoy uses the requested replica count instead; the automatic multi-zone sizing in this section still applies only to the Contour controller. Set `V4_CFG_CONTOUR_ENVOY_AVOID_CAS_NODES: true` to keep Envoy off CAS nodes. By default, nodes labeled `workload.sas.com/class=cas` are excluded. Use `V4_CFG_CONTOUR_ENVOY_CAS_NODE_CLASSES` to specify additional CAS workload class values that Envoy should avoid.

**For detailed information about Contour deployment scenarios, configuration options, and integration with SAS Viya platform, see [Contour Documentation](user/Contour.md).**

| Name | Description | Type | Default | Required | Notes | Tasks |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| CONTOUR_NAME | Contour Helm release name | string | contour | false | | baseline |
| CONTOUR_NAMESPACE | Contour Helm installation namespace | string | projectcontour | false | | baseline |
| CONTOUR_CHART_NAME | Contour Helm chart name | string | contour | false | | baseline |
| CONTOUR_CHART_URL | Contour Helm chart URL | string | https://projectcontour.github.io/helm-charts/ | false | | baseline |
| CONTOUR_CHART_VERSION | Contour Helm chart version | string | 0.9.0 | false | | baseline |
| V4_CFG_CONTOUR_ENVOY_KIND | Envoy workload type for the Contour chart | string | daemonset | false | Supported values: `daemonset`, `deployment`. The default preserves one Envoy pod per eligible node. | baseline |
| V4_CFG_CONTOUR_ENVOY_REPLICA_COUNT | Number of Envoy replicas when `V4_CFG_CONTOUR_ENVOY_KIND` is `deployment` | int | 2 | false | Ignored when Envoy runs as a DaemonSet. | baseline |
| V4_CFG_CONTOUR_ENVOY_AVOID_CAS_NODES | Keep Envoy off CAS nodes | bool | false | false | When `true`, Envoy is restricted away from nodes whose `workload.sas.com/class` label matches a value in `V4_CFG_CONTOUR_ENVOY_CAS_NODE_CLASSES`. | baseline |
| V4_CFG_CONTOUR_ENVOY_CAS_NODE_CLASSES | CAS node workload classes to avoid | list | [cas] | false | Defines the `workload.sas.com/class` values considered CAS nodes when `V4_CFG_CONTOUR_ENVOY_AVOID_CAS_NODES` is `true`. | baseline |
| V4_CFG_CONTOUR_ENVOY_TOPOLOGY_SPREAD_ENABLED | Spread Envoy Deployment replicas across Kubernetes nodes | bool | false | false | When `true` and Envoy uses `kind: deployment`, applies a soft `kubernetes.io/hostname` topology spread constraint with `maxSkew: 1`. | baseline |
| CONTOUR_CONFIG | Contour Helm values | string | See [this file](../roles/baseline/defaults/main.yml) for more information. Altering this value will affect the cluster. | false | | baseline |

### Envoy Gateway

Envoy Gateway is the Gateway API implementation used when `V4_CFG_INGRESS_TYPE` is set to `envoy-gateway`. Unlike Contour, it is installed from a release manifest rather than a Helm chart, but the same configuration metadata pattern applies for the release version and manifest source.

**For detailed information about Envoy Gateway installation, multi-zone behavior, and Gateway API integration, see [Gateway API Documentation](user/GatewayAPI.md).**

| Name | Description | Type | Default | Required | Notes | Tasks |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| GATEWAY_API_VERSION | Gateway API CRD release version | string | v1.5.0 | false | | baseline |
| GATEWAY_API_NAMESPACE_LABEL_MODE | Gateway API install mode for the release manifest | string | standard | false | Supported values: `standard`, `experimental`. | baseline |
| GATEWAY_API_MANIFEST_URL | Gateway API install manifest URL | string | https://github.com/kubernetes-sigs/gateway-api/releases/download/{{ GATEWAY_API_VERSION }}/{{ GATEWAY_API_NAMESPACE_LABEL_MODE }}-install.yaml | false | | baseline |
| ENVOY_GATEWAY_VERSION | Envoy Gateway release version | string | v1.8.3 | false | Minimum supported version for IPv6/dual-stack is `v1.8.2`; default is `v1.8.3`. | baseline |
| ENVOY_GATEWAY_MANIFEST_URL | Envoy Gateway install manifest URL | string | https://github.com/envoyproxy/gateway/releases/download/{{ ENVOY_GATEWAY_VERSION }}/install.yaml | false | | baseline |
| ENVOY_GATEWAY_GATEWAYCLASS_NAME | Envoy Gateway GatewayClass name | string | envoy | false | Used as the default GatewayClass for baseline and Viya-generated resources. | baseline |

### EBS CSI Driver

The EBS CSI driver is only used for kubernetes v1.23 or later AWS EKS clusters.

| Name | Description | Type | Default | Required | Notes | Tasks |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| EBS_CSI_DRIVER_CHART_URL | aws ebs csi driver helm chart url | string | https://kubernetes-sigs.github.io/aws-ebs-csi-driver | false | | baseline |
| EBS_CSI_DRIVER_CHART_NAME| aws ebs csi driver helm chart name | string | aws-ebs-csi-driver | false | | baseline |
| EBS_CSI_DRIVER_CHART_VERSION | aws ebs csi driver helm chart version | string | 2.38.1 | false | | baseline |
| EBS_CSI_DRIVER_CONFIG | aws ebs csi driver helm values | string | see [here](../roles/baseline/defaults/main.yml) | false | | baseline |
| EBS_CSI_DRIVER_ACCOUNT | aws ebs csi driver IAM role ARN | string | | false | Required to enable the aws ebs csi driver on AWS | baseline |
| EBS_CSI_DRIVER_LOCATION | aws region where kubernetes cluster resides | string | us-east-1 | false | | baseline |
|EBS_CSI_RABBITMQ_STORAGE_CLASS_NAME| The EBS CSI storage class name for RabbitMQ | string | gp3-vol-mq | false | | baseline |
|EBS_CSI_RABBITMQ_STORAGE_CLASS_VOLUME_TYPE| The EBS CSI volume type to use for RabbitMQ persistent volumes| string | gp3 | false | Supported values: [`io2`, `io1`, `gp3`]  | baseline |
|EBS_CSI_RABBITMQ_STORAGE_CLASS_IOPS | Total IOPS for the `EBS_CSI_RABBITMQ_STORAGE_CLASS_NAME` storage class | string | 3000 | false | The baseline for gp3 is 3000 IOPS. The maximum for gp3 is 16000 IOPS. | baseline |
|EBS_CSI_RABBITMQ_STORAGE_CLASS_THROUGHPUT| Maximum volume throughput in MiB/s for the `EBS_CSI_RABBITMQ_STORAGE_CLASS_NAME` storage class| string| 400 | false | The maximum value for io2, io1 and gp3 volume types is 1000.| baseline |
|EBS_CSI_CRUNCHY_STORAGE_CLASS_NAME| The EBS CSI storage class name for Crunchy Postgres use| string| gp3-vol-pg | false | | baseline |
|EBS_CSI_CRUNCHY_STORAGE_CLASS_VOLUME_TYPE| The EBS CSI volume type to use for Crunchy Postgres persistent volumes | string | gp3 | false | Supported values: [`io2`, `io1`, `gp3`] | baseline |
|EBS_CSI_CRUNCHY_STORAGE_CLASS_IOPS | Total IOPS for the `EBS_CSI_CRUNCHY_STORAGE_CLASS_NAME` storage class | string | 5000 | false | The maximum for gp3 is 16000 IOPS. | baseline |
|EBS_CSI_CRUNCHY_STORAGE_CLASS_THROUGHPUT | Maximum volume throughput in MiB/s for the `EBS_CSI_CRUNCHY_STORAGE_CLASS_NAME` storage class | string| 400 | false | The maximum value for io2, io1 and gp3 volume types is 1000.| baseline |
|EBS_CSI_CRUNCHY_STORAGE_CLASS_RECLAIM_POLICY | The ReclaimPolicy for the `EBS_CSI_CRUNCHY_STORAGE_CLASS_NAME` storage class. | string | Delete | false | Supported values: [`Delete`, `Retain`] **Note**: If set to `Retain`, manual deletion of the Crunchy Persistent Volumes is required after deleting the PostgresCluster.| baseline |
|CREATE_EBS_GP3_DEFAULT_STORAGE_CLASS | Whether to create a generic gp3 StorageClass and set it as the cluster default | bool | true | false | When `true`, the existing gp2 StorageClass is annotated as non-default and a new `gp3` StorageClass is created as the default. This ensures workloads that rely on the default StorageClass (e.g., OpenDistro, Redis) use gp3 instead of the legacy gp2. | baseline |
|EBS_GP3_DEFAULT_STORAGE_CLASS_NAME | Name of the generic gp3 default StorageClass | string | gp3 | false | | baseline |

### Azure managed disk CSI Driver

The Azure managed disk CSI Driver can only be included at AKS cluster creation time. It is included in all AKS clusters by default, and any AKS clusters created with viya4-iac-azure will have the driver installed. If you did not use the viya4-iac-azure project to create your AKS cluster, ensure that you have enabled the Azure disk CSI driver prior to using this project or disable the creation of the StorageClasses.

By default, two block storage StorageClasses are created using the driver, one for RabbitMQ and one for Crunchy Postgres. The defaults for these StorageClasses are listed below. 

**Note**: The StorageClasses created by viya4-deployment are intended for the Premium SSD v2 or Ultra Disk types. If you would like to use the Premium SSD v1 type or lower, disable creation of the StorageClasses in this project and use one of the default StorageClasses provided by the CSI driver.

| Name | Description | Type | Default | Required | Notes | Tasks |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
|CREATE_AZURE_RABBITMQ_STORAGE_CLASS| Whether to create an Azure files StorageClass for RabbitMQ | bool | true | false | | baseline |
|AZURE_RABBITMQ_STORAGE_CLASS_NAME| The StorageClass name for RabbitMQ | string | managed-csi-premium-v2-mq | false | | baseline |
|AZURE_RABBITMQ_STORAGE_CLASS_SKU_NAME| The disk type SKU name to use for RabbitMQ persistent volumes | string | PremiumV2_LRS | false | Supported values: [`PremiumV2_LRS`, `UltraSSD_LRS`]  | baseline |
|AZURE_RABBITMQ_STORAGE_CLASS_DISKIOPS | Disk total IOPS parameter for the `AZURE_RABBITMQ_STORAGE_CLASS_NAME` storage class|string|3000|false | Refer to the [Azure documentation](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-types) for IOPS limits considerations | baseline |
|AZURE_RABBITMQ_STORAGE_CLASS_THROUGHPUT| Maximum volume throughput in MiB/s for the `AZURE_RABBITMQ_STORAGE_CLASS_NAME` storage class| string| 400 | false | Refer to the [Azure documentation](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-types) for throughput limits considerations | baseline |
|CREATE_AZURE_CRUNCHY_STORAGE_CLASS| Whether to create an Azure files StorageClass for Crunchy Postgres | bool | true | false | | baseline |
|AZURE_CRUNCHY_STORAGE_CLASS_NAME| The StorageClass name for Crunchy Postgres | string| managed-csi-premium-v2-pg | false | | baseline |
|AZURE_CRUNCHY_STORAGE_CLASS_SKU_NAME| The disk type SKU name to use for Crunchy Postgres persistent volumes | string | PremiumV2_LRS | false | Supported values: [`PremiumV2_LRS`, `UltraSSD_LRS`] | baseline |
|AZURE_CRUNCHY_STORAGE_CLASS_DISKIOPS | Disk total IOPS parameter for the `AZURE_CRUNCHY_STORAGE_CLASS_NAME` storage class | string | 5000 | false | Refer to the [Azure documentation](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-types) for IOPS limits considerations | baseline |
|AZURE_CRUNCHY_STORAGE_CLASS_THROUGHPUT | Maximum volume throughput in MiB/s for the `AZURE_CRUNCHY_STORAGE_CLASS_NAME` storage class | string| 400 | false | Refer to the [Azure documentation](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-types) for throughput limits considerations | baseline |
|AZURE_CRUNCHY_STORAGE_CLASS_RECLAIM_POLICY | The ReclaimPolicy for the `AZURE_CRUNCHY_STORAGE_CLASS_NAME` storage class | string | Delete | false | Supported values: [`Delete`, `Retain`] **Note**: If set to `Retain`, manual deletion of the Crunchy Persistent Volumes is required after deleting the PostgresCluster. | baseline |

### GCP Persistent Disk CSI Driver

The GCP Persistent Disk CSI Driver is included in all GKE clusters by default, and any GKE clusters created with viya4-iac-gcp will have the driver installed. If you did not use the viya4-iac-gcp project to create your GKE cluster, ensure that you have enabled the Persistent Disk CSI driver prior to using this project or disable the creation of the StorageClasses.

By default, two block storage StorageClasses are created using the driver, one for RabbitMQ and one for Crunchy Postgres. The defaults for these StorageClasses are listed below.

| Name | Description | Type | Default | Required | Notes | Tasks |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
|CREATE_GCP_RABBITMQ_STORAGE_CLASS| Whether to create a GCP StorageClass for RabbitMQ | bool | true | false | | baseline |
|GCP_RABBITMQ_STORAGE_CLASS_NAME| The StorageClass name for RabbitMQ | string | pd-ssd-mq | false | | baseline |
|GCP_RABBITMQ_STORAGE_CLASS_DISK_TYPE| The persistent disk type to use for RabbitMQ persistent volumes | string | pd-ssd | false | Supported values: [`pd-ssd`, `pd-balanced`, `pd-extreme`] | baseline |
|CREATE_GCP_CRUNCHY_STORAGE_CLASS| Whether to create a GCP StorageClass for Crunchy Postgres | bool | true | false | | baseline |
|GCP_CRUNCHY_STORAGE_CLASS_NAME| The StorageClass name for Crunchy Postgres | string | pd-ssd-pg | false | | baseline |
|GCP_CRUNCHY_STORAGE_CLASS_DISK_TYPE| The persistent disk type to use for Crunchy Postgres persistent volumes | string | pd-ssd | false | Supported values: [`pd-ssd`, `pd-balanced`, `pd-extreme`] | baseline |
|GCP_CRUNCHY_STORAGE_CLASS_RECLAIM_POLICY | The ReclaimPolicy for the `GCP_CRUNCHY_STORAGE_CLASS_NAME` storage class | string | Delete | false | Supported values: [`Delete`, `Retain`] **Note**: If set to `Retain`, manual deletion of the Crunchy Persistent Volumes is required after deleting the PostgresCluster. | baseline |

### GCP Persistent Disk CSI Driver

The GCP Persistent Disk CSI Driver is included in all GKE clusters by default, and any GKE clusters created with viya4-iac-gcp will have the driver installed. If you did not use the viya4-iac-gcp project to create your GKE cluster, ensure that you have enabled the Persistent Disk CSI driver prior to using this project or disable the creation of the StorageClasses.

By default, two block storage StorageClasses are created using the driver, one for RabbitMQ and one for Crunchy Postgres. These StorageClasses provision **zonal** Persistent Disks. They are not Regional PDs and are not zone-redundant. In multi-zone GKE deployments, if zone-redundant RWO block storage is required, disable managed StorageClass creation (`V4_CFG_MANAGE_STORAGE = false`) and create your own StorageClasses with `replication-type: regional-pd`. Refer to the [GCP Regional Persistent Disk documentation](https://cloud.google.com/compute/docs/disks/regional-persistent-disk) for details. The defaults for these StorageClasses are listed below.

| Name | Description | Type | Default | Required | Notes | Tasks |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
|CREATE_GCP_RABBITMQ_STORAGE_CLASS| Whether to create a GCP StorageClass for RabbitMQ | bool | true | false | | baseline |
|GCP_RABBITMQ_STORAGE_CLASS_NAME| The StorageClass name for RabbitMQ | string | pd-ssd-mq | false | | baseline |
|GCP_RABBITMQ_STORAGE_CLASS_DISK_TYPE| The persistent disk type to use for RabbitMQ persistent volumes | string | pd-ssd | false | Supported values: [`pd-ssd`, `pd-balanced`, `pd-extreme`] | baseline |
|CREATE_GCP_CRUNCHY_STORAGE_CLASS| Whether to create a GCP StorageClass for Crunchy Postgres | bool | true | false | | baseline |
|GCP_CRUNCHY_STORAGE_CLASS_NAME| The StorageClass name for Crunchy Postgres | string | pd-ssd-pg | false | | baseline |
|GCP_CRUNCHY_STORAGE_CLASS_DISK_TYPE| The persistent disk type to use for Crunchy Postgres persistent volumes | string | pd-ssd | false | Supported values: [`pd-ssd`, `pd-balanced`, `pd-extreme`] | baseline |
|GCP_CRUNCHY_STORAGE_CLASS_RECLAIM_POLICY | The ReclaimPolicy for the `GCP_CRUNCHY_STORAGE_CLASS_NAME` storage class | string | Delete | false | Supported values: [`Delete`, `Retain`] **Note**: If set to `Retain`, manual deletion of the Crunchy Persistent Volumes is required after deleting the PostgresCluster. | baseline |

### Ingress-nginx

| Name | Description | Type | Default | Required | Notes | Tasks |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| INGRESS_NGINX_NAMESPACE | NGINX Ingress Helm installation namespace | string | ingress-nginx | false | | baseline |
| INGRESS_NGINX_CHART_URL | NGINX Ingress Helm chart URL | string | See [this document](https://kubernetes.github.io/ingress-nginx) for more information. | false | | baseline |
| INGRESS_NGINX_CHART_NAME | NGINX Ingress Helm chart name | string | ingress-nginx | false | | baseline |
| INGRESS_NGINX_CHART_VERSION | NGINX Ingress Helm chart version | string | "" | false | If left as "" (empty string), version `4.13.0` is used for Kubernetes clusters >= 1.29.X; for clusters <= 1.28.X, this must be set manually to avoid errors; for cadence ≤ 2025.07, version `4.12.0` is supported (note: Viya is not supported with `4.13.0`); for cadence ≥ 2025.08, any `1.13.x` version is supported — see [Supported Versions table](https://github.com/kubernetes/ingress-nginx/?tab=readme-ov-file#supported-versions-table) for details. | baseline |
| INGRESS_NGINX_CONFIG | NGINX Ingress Helm values | string | See [this file](../roles/baseline/defaults/main.yml) for more information. Altering this value will affect the cluster. | false | | baseline |

### Metrics Server

Kubernetes Metrics Server installation is currently only applicable for AWS EKS clusters. Google GKE and Azure AKS already have a metric server provided by default.

| Name | Description | Type | Default | Required | Notes | Tasks |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| METRICS_SERVER_ENABLED | Whether to deploy Metrics Server | bool | true | false | | baseline |
| METRICS_SERVER_CHART_URL | Metrics Server Helm chart url | string | Go [here](https://kubernetes-sigs.github.io/metrics-server/) for more information. | false | If an existing Metrics Server is installed, these options are ignored. | baseline |
| METRICS_SERVER_CHART_NAME | Metrics Server Helm chart name | string | metrics-server | false | If an existing Metrics Server is installed, these options are ignored. | baseline |
| METRICS_SERVER_CHART_VERSION | Metrics Server Helm chart version | string | 6.6.5 | false | If an existing Metrics Server is installed, these options are ignored. See [Artifact Hub](https://artifacthub.io/packages/helm/metrics-server/metrics-server) to determine application version.| baseline |
| METRICS_SERVER_CONFIG | Metrics Server Helm values | string | See [this file](../roles/baseline/defaults/main.yml) for more information. | false | If an existing Metrics Server is installed, these options are ignored. | baseline |

### NFS Client

The NFS client is currently supported by the csi-driver-nfs.

| Name | Description | Type | Default | Required | Notes | Tasks |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| CSI_DRIVER_NFS_NAMESPACE | csi-driver-nfs Helm installation namespace | string | kube-system | false | | baseline |
| CSI_DRIVER_NFS_CHART_URL | csi-driver-nfs Helm chart URL | string | Go [here](https://github.com/kubernetes-csi/csi-driver-nfs/) for more information. | false | | baseline |
| CSI_DRIVER_NFS_CHART_NAME | csi-driver-nfs Helm chart name | string | csi-driver-nfs | false | | baseline |
| CSI_DRIVER_NFS_CHART_VERSION | csi-driver-nfs Helm chart version | string | 4.13.4 | false | | baseline |
| CSI_DRIVER_NFS_CONFIG | csi-driver-nfs Helm values | string | See [this file](../roles/baseline/defaults/main.yml) for more information. | false | | baseline |

### Postgres NFS Client

The Postgres NFS client is currently supported by the csi-driver-nfs. It creates the storage class used by 2022.10 and later internal postgres instances.

| Name | Description | Type | Default | Required | Notes | Tasks |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| CSI_DRIVER_NFS_PG_NAMESPACE | csi-driver-nfs Helm installation namespace | string | nfs-client | false | | baseline |
| CSI_DRIVER_NFS_PG_CHART_URL | csi-driver-nfs Helm chart URL | string | Go [here](https://github.com/kubernetes-csi/csi-driver-nfs/) for more information. | false | | baseline |
| CSI_DRIVER_NFS_PG_CHART_NAME | csi-driver-nfs Helm chart name | string | csi-driver-nfs | false | | baseline |
| CSI_DRIVER_NFS_PG_CHART_VERSION | csi-driver-nfs Helm chart version | string | 4.13.4 | false | | baseline |
| CSI_DRIVER_NFS_PG_CONFIG | csi-driver-nfs Helm values | string | See [this file](../roles/baseline/defaults/main.yml) for more information. | false | | baseline |
