### Installing the Watson Knowledge Catalog

#### Pre-Installation tasks

- [ ] Cluster Size Requirements
- [ ] Setting up Persistent Storage
- [ ] Creating Project namespaces
- [ ] Obtaining prerequisites
- [ ] Mirror images to you container registry
- [ ] Configuring your cluster to pull Cloud Pak for Data images
- [ ] Installing Cloud Pak foundational services
- [ ] Creating operator subscriptions
- [ ] Creating Custom sercurity context constraints for services
- [ ] Changing required node settings

***


## Cluster Sizing and Requires
Depending on the Service bundle, Number of compute node, CPU, Memory and Persistent storages need to be sized.


## Configuring your cluster to pull Cloud Pak for Data images

```
oc extract secret/pull-secret -n openshift-config

export PRIVATE_REGISTRY_USER=admin
export PRIVATE_REGISTRY_TOKEN=adminpass

pull_secret=$(echo -n "$PRIVATE_REGISTRY_USER:$PRIVATE_REGISTRY_TOKEN" | base64 -w0)

oc get secret/pull-secret -n openshift-config \
  -o jsonpath='{.data.\.dockerconfigjson}' | base64 -d | \
  sed -e 's|:{|:{"ai.ibmcloudpack.com:5000":{"auth":"'$pull_secret'"\},|' > /tmp/dockerconfig.json

oc set data secret/pull-secret -n openshift-config --from-file=.dockerconfigjson=/tmp/dockerconfig.json
```

### Image Content Source Policy
```
cat <<EOF |oc apply -f -
apiVersion: operator.openshift.io/v1alpha1
kind: ImageContentSourcePolicy
metadata:
  name: cloud-pak-for-data-mirror
spec:
  repositoryDigestMirrors:
  - mirrors:
    - ${PRIVATE_REGISTRY}
    source: quay.io/opencloudio
  - mirrors:
    - ${PRIVATE_REGISTRY}
    source: cp.icr.io/cp
  - mirrors:
    - ${PRIVATE_REGISTRY}
    source: icr.io/cpopen
EOF
```