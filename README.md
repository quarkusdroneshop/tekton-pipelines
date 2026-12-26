# Docs
Please see the Github Pages Site for complete documentation: [quarkusdroneshop.github.io](https://quarkusdroneshop.github.io)

# quarkusdroneshop Tekton pipelines Guide

### Requirements 
* [Postgres Operator](https://github.com/quarkusdroneshop/quarkusdroneshop-helm/wiki#install-postgres-operator)
* AMQ Streams

**Once Postgres Operator Database is installed run the following below**
```
$ curl -OL https://raw.githubusercontent.com/quarkusdroneshop/quarkusdroneshop-ansible/master/files/deploy-quarkusdroneshop-ansible.sh
$ chmod +x deploy-quarkusdroneshop-ansible.sh
$ NAMESPACE=quarkusdroneshop-homeoffice
$  sed -i "s/quarkusdroneshop-demo/${NAMESPACE}/g" deploy-quarkusdroneshop-ansible.sh
$ ./deploy-quarkusdroneshop-ansible.sh 
 Options:
  -d      Add domain 
  -o      OpenShift Token
  -p      Postgres Password
  -s      Store ID
  -h      Display this help and exit
  -r      Destroy droneshop 
  To deploy qaurkusdroneshop-ansible playbooks
  ./deploy-quarkusdroneshop-ansible.sh  -d ocp4.example.com -o sha-123456789 -p 123456789 -s ATLANTA
$  ./deploy-quarkusdroneshop-ansible.sh  -d ocp4.example.com -o sha-123456789 -p 123456789 -s ATLANTA
```

**Install OpenShift Pipelines**
```
cat <<EOF | oc -n openshift-operators create -f -
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: openshift-pipelines-operator-rh
spec:
  channel: stable
  installPlanApproval: Automatic
  name: openshift-pipelines-operator-rh
  source: redhat-operators
  sourceNamespace: openshift-marketplace
EOF
```

**Install tkn cli**  
`on linux AMD 64`
```
# Get the tar.xz
curl -LO https://github.com/tektoncd/cli/releases/download/v0.18.0/tkn_0.18.0_Linux_x86_64.tar.gz
# Extract tkn to your PATH (e.g. /usr/local/bin)
sudo tar xvzf tkn_0.18.0_Linux_x86_64.tar.gz -C /usr/local/bin/ tkn
```

`on mac`
```
brew install tektoncd-cli
```

**Create Quarkus Drone Shop project**
```
oc new-project quarkusdroneshop-cicd
```

**Set up quay permissions**
```
oc  create -f sa/pipeline-sa.yaml 
```
**Set privileged containers for the pushImageroQuay task OCP 4.7.x**
```
oc adm policy add-scc-to-user privileged -z pipeline -n  quarkusdroneshop-cicd
```

**Set quay credentials**  
```
$ cat quay-secret.yml
apiVersion: v1
kind: Secret
metadata:
  name: quay-auth-secret
data:
  .dockerconfigjson: changeinfo==
type: kubernetes.io/dockerconfigjson
```

**Create secret**
```
oc create -f quay-secret.yml --namespace=quarkusdroneshop-cicd
```

**configure slack webhook**  
* [tekton hub](https://hub-preview.tekton.dev/) 
* [Sending messages using Incoming Webhooks](https://api.slack.com/messaging/webhooks)
```
# oc create -f event-notification/send-to-webhook-slack.yaml -n quarkusdroneshop-cicd
# WEBHOOKURL=https://hooks.slack.com/services/xxxxx/Xxxxxx
# cat >webhook-secret.yaml<<YAML
kind: Secret
apiVersion: v1
metadata:
  name: webhook-secret
stringData:
  url: ${WEBHOOKURL}
YAML
# oc create -f webhook-secret.yaml -n quarkusdroneshop-cicd
```

## HOME Office (Backoffice)
**quarkusdroneshop-homeoffice-ui tekton pipeline**  
[quarkusdroneshop-homeoffice-ui](https://github.com/quarkusdroneshop/quarkusdroneshop-homeoffice-ui/blob/main/pipeline/quarkusdroneshop-homeoffice-ui/README.md) (リポジトリの中に移しました)

**homeoffice-backend tekton pipeline**  
[homeoffice-backend](homeoffice-backend/README.md)

**homeoffice-ingress tekton pipeline**  
[homeoffice-ingress](homeoffice-ingress/README.md)


## Store front microservices  

**quarkusdroneshop-qdca10 tekton pipeline**  
[quarkusdroneshop-qdca10](https://github.com/quarkusdroneshop/quarkusdroneshop-qdca10/blob/main/pipeline/quarkusdroneshop-qdca10/README.md) (リポジトリの中に移しました)

**quarkusdroneshop-counter tekton pipeline**  
[quarkusdroneshop-counter](https://github.com/quarkusdroneshop/quarkusdroneshop-counter/blob/main/pipeline/quarkusdroneshop-counter/README.md) (リポジトリの中に移しました)

**quarkusdroneshop-qdca10pro tekton pipeline**  
[quarkusdroneshop-qdca10pro](https://github.com/quarkusdroneshop/quarkusdroneshop-qdca10pro/blob/main/pipeline/quarkusdroneshop-qdca10pro/README.md) (リポジトリの中に移しました)

**quarkusdroneshop-web tekton pipeline**   
[quarkusdroneshop-web](https://github.com/quarkusdroneshop/quarkusdroneshop-web/blob/main/pipeline/quarkusdroneshop-web/README.md) (リポジトリの中に移しました)

## RHEL Edge Pipelines
**quarkusdroneshop-majestic-monolith tekton pipeline**   
[quarkusdroneshop-majestic-monolith](quarkusdroneshop-majestic-monolith/README.md)

## 共通の Maven Task

`common-functions/tasks/` にあります。アプリの Java の版に合わせて使います。

| Task 名 | ファイル | 用途 |
|---|---|---|
| `maven-no-settings25` | `maven25.yaml` | JDK 25 のビルドとテスト |
| `maven-playwright25` | `maven25-playwright.yaml` | JDK 25 で Playwright の E2E テスト (ブラウザ込み) |

JDK 21 用は `maven21.yaml`、`maven21-playwright.yaml` です。

## Pipeline の構成

                         GitHub Repository
                               │
                               ▼
                    fetch-repository (git-clone)
                               │
              ┌────────────────┴────────────────┐
              │                                 │
              ▼                                 ▼
      Maven Unit Test                  Checkstyle
     (clean test)                (checkstyle:check)
              │                                 │
              │                                 ▼
              │                             PMD Scan
              │                        (pmd:pmd)
              │                                 │
              │                                 ▼
              │                         Semgrep Scan
              │                    (SAST / Secrets)
              │                                 │
              │                                 ▼
              │                         Gitleaks Scan
              │                    (Secret Detection)
              │                                 │
              │                                 ▼
              │                          Trivy Scan
              │                (Vulnerability + Secret)
              │                                 │
              │                                 ▼
              └───────────────┬─────────────────┘
                              │
                              ▼
                       SpotBugs Scan
                    (spotbugs:spotbugs)
                              │
                              ▼
                     Maven Integration Test
                  (Failsafe Integration Test)
                              │
                              ▼
                    Push to OpenShift Apps
                 (BuildConfig / Deployment)
                              │
                              ▼
                        Wapiti Scan
                  (Dynamic Security Test)
                              │
                              ▼
                     Generate HTML Report
                     (exec:generate-report)
                              │
                              ▼
                     Print CSV Summary
                     (print-csv-table)
                              │
                              ▼
                    Publish Test Report
                              │
                              ▼
                     Pipeline Summary
                    (Tekton Results API)