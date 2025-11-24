# llm-d-eks

Run llm-d on EKS

## Setup

Open Environment AWS (Demo.redhat) <https://catalog.demo.redhat.com/catalog?search=blank&item=babylon-catalog-prod%2Fsandboxes-gpte.sandbox-open.prod>

<https://docs.aws.amazon.com/eks/latest/eksctl/installation.html>

```sh
aws configure
eksctl create cluster
```

GPU node group

```sh
cluster_name=my-cluster-name
cluster_name=fabulous-badger-1764007365
cat <<EOF > ./hack/clusterconfig.yaml
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig
metadata:
  name: ${cluster_name}
  region: us-east-2
managedNodeGroups: # or nodeGroups for self-managed nodegroups
  - name: gpu-nodes
    instanceType: g4dn.xlarge
    minSize: 1
    maxSize: 2
    desiredCapacity: 1
    taints:
      - key: only-gpu-workloads
        value: "true"
        effect: NoSchedule
EOF
eksctl create nodegroup -f ./hack/clusterconfig.yaml 
```

<https://github.com/llm-d/llm-d/blob/v0.3.1/guides/prereq/gateway-provider/README.md>
<https://github.com/llm-d-incubation/llm-d-infra/blob/main/charts/llm-d-infra/README.md#tldr>
<https://github.com/llm-d-incubation/llm-d-modelservice/blob/main/README.md#getting-started>

<https://docs.aws.amazon.com/batch/latest/userguide/create-gpu-cluster-eks.html>
