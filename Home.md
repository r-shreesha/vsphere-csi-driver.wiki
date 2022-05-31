# Learnings at VMware

- [VC Login](#vc_login)
- [Pod Deletion](#pod_delete)
- [Reverting Git Commits](#reverting_git_commits)
- [Taints](#taints)
- [Building File Share Testbed](#building_file_share_testbed)
- [Building Spherelet](#building_spherelet)
- [Building External Provisioner](#building_external_provisioner)
- [Building App Platform Operator](#building_app_platform_operator)
- [Enabling Sample Operator](#enabling_sample_operator)
- [Update Sample Image](#update_sample)
- [Building Sample Operator](#building_sample_operator)
- [Pruning old docker images](#docker_prune)
- [Building WCPSVC](#build_wcpsvc)
- [Development in VC(WCPSVC)](#wcpsvc)

### Logging into VC<a id="vc_login"></a>
```
ssh root@<VC-IP> '/usr/lib/vmware-wcp/decryptK8Pwd.py'
password: vmware
```
### For deleting the pod immediately <a id="pod_delete"></a>
```
kubectl delete pod <PODNAME> --grace-period=0 --force --namespace <NAMESPACE>
```

### Tainting <a id="taints"></a>
```
k taint nodes k8s-node-0627 my-taint=test:NoSchedule
k taint nodes k8s-node-0627 my-taint=test:NoExecute
```

### Removing Taints:
```
k taint nodes k8s-node-0627 my-taint:NoSchedule-
k taint nodes k8s-node-0627 my-taint:NoExecute-
```

## Building File-share Testbed <a id="building_file_share_testbed"></a>
```
-bash-4.1$ ./deploy-cns-fs.sh  --vcvaBuild ob-15799290 --esxBuild ob-15799291

Logging into /tmp/nimbus-rshreesha/vsan-20200311-165731-20754w/deploy-cns-testbed-fileservice.log

2020-03-11 16:57:31 Deploying cns file share test bed, logs are in
/tmp/nimbus-rshreesha/vsan-20200311-165731-20754w ...

May take 40 ~ 60 minutes to finish, please be patient!
Overall nimbus testbed deployment log: /tmp/nimbus-rshreesha/vsan-20200311-165731-20754w/nimbus-test-launcher.txt

vcva: ob-15799290
esx: ob-15799291

2020-03-11 17:28:00 Testbed deployed:
VC: 10.78.170.200 ESX: 10.78.161.158, 10.78.175.16, 10.78.165.194, 10.78.170.78 NFS:10.78.166.250


Note: the testbed lease is 12 hours, please extend it if needed.

To run test, do:
/tmp/nimbus-rshreesha/vsan-20200311-165731-20754w/test-vpx-generic-4esx-pxeInstall-vcva-8gbmem/test-vpx-code/bora/vpx/tests/test-vpx  -g cns-fvt-fs --skip-cleanup --serial-only -x dsType=vsan -x observer=False -x useDvs=False --include-vsan-pyvmomi-async --vsan-fvt -x enablePerfSvc=False -x cmmdsNetworkTool=False -x runTestAnalysis=False -x enableSlowColdIoVm=False -x clientLog=True -x reinstallVIB=0 -x clomdmemleakcheck=False -x observerNotRequired=1 -x observer=False --vcqetestware-branch main -x vdfs_build=ob-server --log-dir=/tmp/nimbus-rshreesha/vsan-20200311-165731-20754w/test-vpx-generic-4esx-pxeInstall-vcva-8gbmem --testbedInfoJsonFile=/tmp/nimbus-rshreesha/vsan-20200311-165731-20754w/test-vpx-generic-4esx-pxeInstall-vcva-8gbmem/testbedInfo.json --esx-hosts=10.78.165.194,10.78.161.158,10.78.175.16,10.78.170.78 --nfs-host=10.78.166.250 --vsanFs-linux-clients=10.78.168.67,10.78.175.39 --static-ip-service-endpoint=http://10.78.168.112:4827/nsips --vc-host=10.78.170.200 --vc-build=ob-15799290


To extend lease:

/mts/git/bin/nimbus-ctl --lease 7 --testbed extend_lease cns-file-20754w
```
-------------------------------------------------------------------------------

## For logging into the container of controller pod in WCP cluster:
```
This will be running in one of the master node. Try in all of them using the external IP from VC UI:
Password is same for all - The one you receive from decryptK8Pwd.py

docker ps | grep k8s_vsphere-csi-controller_vsphere-csi
And then docker exec -it <container-id> /bin/bash
```
# Building Spherelet:<a id="building_spherelet"></a>
```
git checkout -b topic/rshreesha/add-nodeName-in-CSINodeTopology
//make the changes

make build 
make publish --> this will create spherelet.vib

git push --set-upstream origin topic/rshreesha/add-nodeName-in-CSINodeTopology

gobuild sandbox queue spherelet --branch topic/rshreesha/add-nodeName-in-CSINodeTopology --buildtype beta --no-changeset
	Building on branch: topic/rshreesha/add-nodeName-in-CSINodeTopology
	Using changeset: False
	Using buildtype: beta
 	** Base submitted changeset to sync to or "latest"
 	** (the pending changesets will be applied on top of this baseline) [latest]:
	Syncing to change: 586a7af936a112edaf58e44f88fd6e748202c92a
	Associating build with user: rshreesha
	Sending email notifications to: rshreesha
	Validating targets ...
	gobuild-target-info: Got 31 files from Git repository "ssh://git@git.eng.vmware.com/core-build/spherelet.git"
 	+ Target spherelet is ok
 	** Deliverables and logs are kept for every build.
 	** Do you need the intermediate output for these targets: spherelet? [no]:
	Not storing the intermediate build output
	Posting sandbox build to queue (this may take some time) ...
	Build 34477451 queued (spherelet/topic/rshreesha/add-nodeName-in-CSINodeTopology): https://buildweb.eng.vmware.com/sb/34477451/

After this sandbox build is succeeded, then trigger a WCP jenkins build by specifying this spherelet build:
https://wcp.svc.eng.vmware.com/job/dev-integrate-wcp/

-bash-4.1$ git branch
* topic/rshreesha/add-nodeName-in-CSINodeTopology
  vmware-20190124

-bash-4.1$ gobuild sandbox queue spherelet --branch topic/rshreesha/add-nodeName-in-CSINodeTopology --buildtype beta --no-changeset
Building on branch: topic/rshreesha/add-nodeName-in-CSINodeTopology
Using changeset: False
Using buildtype: beta
 ** Base submitted changeset to sync to or "latest"
 ** (the pending changesets will be applied on top of this baseline) [latest]:
Syncing to change: 586a7af936a112edaf58e44f88fd6e748202c92a
Associating build with user: rshreesha
Sending email notifications to: rshreesha
Validating targets ...
gobuild-target-info: Got 31 files from Git repository "ssh://git@git.eng.vmware.com/core-build/spherelet.git"
 + Target spherelet is ok
 ** Deliverables and logs are kept for every build.
 ** Do you need the intermediate output for these targets: spherelet? [no]:
Not storing the intermediate build output
Posting sandbox build to queue (this may take some time) ...
Build 34477451 queued (spherelet/topic/rshreesha/add-nodeName-in-CSINodeTopology): https://buildweb.eng.vmware.com/sb/34477451/
```

## Deploying Spherelet manually:
```
1. on esx host: cp /etc/vmware/spherelet/* /vmfs/volume/datastore1/<somewhere>; 
2. on dev machine make deploy HOST=$esxip ; 
3. on esx host cp  /vmfs/volume/datastore1/<somewhere>/* /etc/vmware/spherelet/
4. /etc/init.d/spherelet restart
```

## Raising review requests to reviewBoard in DBC
Create a config file as shown below:
```
$ cat ~/.reviewboardrc
REVIEWBOARD_URL = "https://reviewboard.eng.vmware.com/"
DISABLE_SSL_VERIFICATION = True
```


git-post (/mts/git/tools/bin/git-post)

If you run into issues:
```
-bash-4.1$ /mts/git/tools/bin/git-post
Traceback (most recent call last):
  File "/mts/git/tools/bin/git-post", line 8, in <module>
    import argparse
ImportError: No module named argparse
```

Fix:
export PATH=/build/toolchain/lin64/python-3.5.2-openssl1.0.2/bin:${PATH}
export PATH=/build/toolchain/lin64/python-2.7.9-openssl1.0.1t/bin:${PATH}

## Unit Test Execution for Spherelet:
#### Compile
(use either `1` or `2` of the following)
1. `make tests`  to compile all tests 
2. `make /<absolute spherelet repopath>/build/publish/test.pkg.csi.node` to compile a specific test

#### Transferring the test binary to ESX host: (use one of the following methods)
 - mount your directory on the ESX host
 - copy it over into a datastore(/vmfs/volumes/(local/nfs))

#### Running the test
`./build/publish/test.pkg.csi.node -test.v` on the ESX host where the binary was copied. 




# Building External Provisioner:<a id="building_external_provisioner"></a>

### Compiling

```
$ docker run -v `pwd`:/go/src/github.com/kubernetes-csi/external-provisioner -w /go/src/github.com/kubernetes-csi/external-provisioner -e CGO_ENABLED=0 -e GOOS=linux -e GOARCH=amd64 golang:1.11 sh -c 'go build -ldflags '\''-X main.version=v1.0.1_vmware.1-2-g84a1f31 -extldflags "-static" -w -s'\'' -o bin/csi-provisioner ./cmd/csi-provisioner'


$ ls -lart bin
total 64640
drwxr-xr-x  29 rshreesha  staff       928 Mar 25 12:20 ..
drwxr-xr-x   3 rshreesha  staff        96 Mar 25 12:37 .
-rwxr-xr-x   1 rshreesha  staff  33094112 Mar 25 12:37 csi-provisioner
```

### Building


```
docker build -t <artifactory-repo/image-name:tag-name> .
docker push <artifactory-repo/image-name:tag-name>
```

# Reverting multiple contiguous git commits into a single commit <a id="reverting_git_commits"></a>
The following example shows to undo top 4 commits in the local repository:
```
git revert --no-commit HEAD~4..HEAD
```
For Reverting random commits, refer https://www.youtube.com/watch?v=uVj9ut7mJgs

# Building App Platform Operator <a id="building_app_platform_operator"></a>
```
$ git clone git@gitlab.eng.vmware.com:core-build/wcp-appplatform-operator.git
Cloning into 'wcp-appplatform-operator'...
remote: Enumerating objects: 2357, done.
remote: Counting objects: 100% (2357/2357), done.
remote: Compressing objects: 100% (857/857), done.
remote: Total 2357 (delta 1458), reused 2285 (delta 1421)
Receiving objects: 100% (2357/2357), 502.79 KiB | 0 bytes/s, done.
Resolving deltas: 100% (1458/1458), done.
Checking connectivity... done.

$ cd wcp-appplatform-operator

$ ls
Dockerfile     Gopkg.lock     Gopkg.toml     Makefile       PROJECT        README.md      build-yamls.sh cmd            config         docs           hack           pkg            pyoperator     support

$ echo $GOPATH
/Users/rshreesha/go

$ dep ensure -v
Warning: the following project(s) have [[constraint]] stanzas in Gopkg.toml:

  ✗  k8s.io/kubernetes
  ✗  k8s.io/metrics

However, these projects are not direct dependencies of the current project:
they are not imported in any .go files, nor are they in the 'required' list in
Gopkg.toml. Dep only applies [[constraint]] rules to direct dependencies, so
these rules will have no effect.

Either import/require packages from these projects so that they become direct
dependencies, or convert each [[constraint]] to an [[override]] to enforce rules
on these projects, if they happen to be transitive dependencies.

(1/72) Wrote github.com/mitchellh/reflectwalk@v1.0.1
(2/72) Wrote github.com/huandu/xstrings@v1.3.0
(3/72) Wrote golang.org/x/tools@master
(4/72) Wrote github.com/prometheus/procfs@master
(5/72) Wrote github.com/prometheus/client_model@master
(6/72) Wrote github.com/spf13/cobra@v0.0.3
(7/72) Wrote github.com/google/go-cmp@v0.3.1
(8/72) Wrote github.com/modern-go/concurrent@1.0.3
(9/72) Wrote github.com/pkg/errors@v0.8.1
(10/72) Wrote github.com/prometheus/client_golang@v0.9.2
(11/72) Wrote github.com/emicklei/go-restful@v2.9.3
(12/72) Wrote github.com/prometheus/common@v0.3.0
(13/72) Wrote sigs.k8s.io/yaml@v1.1.0
(14/72) Wrote github.com/golang/protobuf@v1.3.1
(15/72) Wrote github.com/modern-go/reflect2@1.0.1
(16/72) Wrote github.com/onsi/ginkgo@v1.8.0
(17/72) Wrote github.com/Masterminds/semver@v3.0.3
(18/72) Wrote github.com/imdario/mergo@v0.3.7
(19/72) Wrote github.com/Masterminds/goutils@v1.1.0
(20/72) Wrote cloud.google.com/go@v0.37.4
(21/72) Wrote github.com/inconshreveable/mousetrap@v1.0
(22/72) Wrote github.com/mattn/go-colorable@v0.0.9
(23/72) Wrote github.com/json-iterator/go@v1.1.6
(24/72) Wrote github.com/Masterminds/sprig@v2.22.0
(25/72) Wrote github.com/onsi/gomega@v1.5.0
(26/72) Wrote github.com/davecgh/go-spew@v1.1.1
(27/72) Wrote github.com/beorn7/perks@master
(28/72) Wrote golang.org/x/oauth2@master
(29/72) Wrote golang.org/x/sys@master
(30/72) Wrote golang.org/x/net@master
(31/72) Wrote golang.org/x/text@v0.3.0
(32/72) Wrote github.com/hpcloud/tail@v1.0.0
(33/72) Wrote github.com/hashicorp/golang-lru@v0.5.1
(34/72) Wrote github.com/googleapis/gnostic@v0.2.0
(35/72) Wrote k8s.io/kube-openapi@master
(36/72) Wrote k8s.io/klog@v0.2.0
(37/72) Wrote k8s.io/utils@master
(38/72) Wrote gopkg.in/inf.v0@v0.9.1
(39/72) Wrote golang.org/x/time@master
(40/72) Wrote gomodules.xyz/jsonpatch@v2.0.1
(41/72) Wrote k8s.io/apiextensions-apiserver (from git@gitlab.eng.vmware.com:core-build/mirrors_github_apiextensions-apiserver.git)@2eb9534bc0ea40a8072fd0a7492d91d6989c726c
(42/72) Wrote github.com/fatih/color@v1.7.0
(43/72) Wrote sigs.k8s.io/controller-runtime@v0.4.0
(44/72) Wrote google.golang.org/appengine@v1.5.0
(45/72) Wrote github.com/google/gofuzz@v1.0.0
(46/72) Wrote k8s.io/apimachinery (from git@gitlab.eng.vmware.com:core-build/mirrors_github_kubernetes_apimachinery.git)@731dcecc205498f52a21b12e311af095efb4b188
(47/72) Wrote k8s.io/client-go (from git@gitlab.eng.vmware.com:core-build/mirrors_github_kubernetes_client-go.git)@9927afa2880713c4332723b7f0865adee5e63a7b
(48/72) Wrote github.com/go-logr/zapr@v0.1.1
(49/72) Wrote gopkg.in/fsnotify.v1 (from https://github.com/fsnotify/fsnotify.git)@v1.4.7
(50/72) Wrote github.com/spf13/pflag@v1.0.3
(51/72) Wrote go.uber.org/atomic@v1.3.2
(52/72) Wrote golang.org/x/crypto@master
(53/72) Wrote github.com/gobuffalo/flect@v0.1.7
(54/72) Wrote gopkg.in/yaml.v2@v2.2.2
(55/72) Wrote github.com/gogo/protobuf@v1.2.1
(56/72) Wrote github.com/golang/groupcache@master
(57/72) Wrote go.uber.org/multierr@v1.1.0
(58/72) Wrote k8s.io/gengo@master
(59/72) Wrote sigs.k8s.io/testing_frameworks@v0.1.1
(60/72) Wrote github.com/mattn/go-isatty@v0.0.11
(61/72) Wrote gopkg.in/yaml.v3@v3
(62/72) Wrote gopkg.in/tomb.v1@v1
(63/72) Wrote k8s.io/code-generator@kubernetes-1.17.4
(64/72) Wrote go.uber.org/zap@v1.9.1
(65/72) Wrote sigs.k8s.io/controller-tools@v0.2.8
(66/72) Wrote github.com/go-logr/logr@v0.1.0
(67/72) Wrote github.com/mitchellh/copystructure@v1.0.0
(68/72) Wrote github.com/evanphx/json-patch@v4.5.0
(69/72) Wrote github.com/google/uuid@v1.1.1
(70/72) Wrote github.com/matttproud/golang_protobuf_extensions@v1.0.1
(71/72) Wrote golang.org/x/xerrors@master
(72/72) Wrote k8s.io/api (from git@gitlab.eng.vmware.com:core-build/mirrors_github_kubernetes_api.git)@d3c87f2f52e31c74a4ccb065b706b688f4e6341d

// Go to build-web, search for `wcp-agent` in Products and search. Pick the first successful `Release` build and in the `Deliverables` tab, 
// copy the link to authproxy.tar.gz

$ wget http://build-squid.eng.vmware.com/build/mts/release/bora-16163398/publish/VMware-wcp-authproxy-0.0.1-16163398.tar.gz
--2020-05-06 11:23:27--  http://build-squid.eng.vmware.com/build/mts/release/bora-16163398/publish/VMware-wcp-authproxy-0.0.1-16163398.tar.gz
Resolving build-squid.eng.vmware.com (build-squid.eng.vmware.com)... 10.182.21.132, 10.182.21.135, 10.182.24.3, ...
Connecting to build-squid.eng.vmware.com (build-squid.eng.vmware.com)|10.182.21.132|:80... connected.
HTTP request sent, awaiting response... 200 OK
Length: 1406218 (1.3M) [text/plain]
Saving to: ‘VMware-wcp-authproxy-0.0.1-16163398.tar.gz’

VMware-wcp-authproxy-0.0.1-16163398.tar.gz                      100%[======================================================================================================================================================>]   1.34M  3.65MB/s    in 0.4s

2020-05-06 11:23:27 (3.65 MB/s) - ‘VMware-wcp-authproxy-0.0.1-16163398.tar.gz’ saved [1406218/1406218]

$ ls
Dockerfile                                 PROJECT                                    cmd                                        pkg
Gopkg.lock                                 README.md                                  config                                     pyoperator
Gopkg.toml                                 VMware-wcp-authproxy-0.0.1-16163398.tar.gz docs                                       support
Makefile                                   build-yamls.sh                             hack                                       vendor


$ mkdir tmp

$ mv VMware-wcp-authproxy-0.0.1-16163398.tar.gz tmp

$ cd tmp

$ tar -zxvf VMware-wcp-authproxy-0.0.1-16163398.tar.gz

# rshreesha @ rshreesha-a01 in ~/go/src/gitlab.eng.vmware.com/core-build/wcp-appplatform-operator/tmp# [11:24:36]
$ cd ..

$ cp -r tmp/authproxy/pyVim tmp/authproxy/pyVmomi tmp/authproxy/lib tmp/authproxy/vapi pyoperator

$ make manager
go generate ./pkg/... ./cmd/...
go fmt ./pkg/... ./cmd/...
CGO_ENABLED=0 go vet ./pkg/... ./cmd/...
go build -o bin/manager gitlab.eng.vmware.com/core-build/wcp-appplatform-operator/cmd/manager

$ time make generate manager docker-build IMG=sabu-persistence-service-docker-local.artifactory.eng.vmware.com/appplatform-operator:shreesha21-may-6
```

# Building VC:<a id="build_vc"></a>
```
gobuild sandbox queue vcenter-all --accept-defaults --buildtype release --branch vc-7.0.0.10100-psp --changeset=7998451 --component-builds=cayman_stateless_photon=sb-35849406
```

# Logging into Guest Cluster <a id="gc_login"></a>
```
kubectl get secret -A | grep gc-e2e | grep kubeconfig
kubectl -n test-gc-e2e-demo-ns get secret test-cluster-e2e-script-kubeconfig -o jsonpath='{.data.value}' | base64 -d > tkgc
export KUBECONFIG=./tkgc
```

# Enabling Sample Operator: <a id="enabling_sample_operator"></a>

```
$ kubectl -n vmware-system-appplatform-operator-system get configmaps -oyaml
apiVersion: v1
items:
- apiVersion: v1
  data:
    AddSampleService: "true"
  kind: ConfigMap
  metadata:
    creationTimestamp: "2020-06-10T23:02:39Z"
    name: psp-config
    namespace: vmware-system-appplatform-operator-system
    resourceVersion: "113488"
    selfLink: /api/v1/namespaces/vmware-system-appplatform-operator-system/configmaps/psp-config
    uid: ba59eba1-19cb-44db-bb38-7b5f9a7e21ba
kind: List
metadata:
  resourceVersion: ""
  selfLink: ""
```

Label this config-map as:

`$ kubectl -n vmware-system-appplatform-operator-system label configmap/psp-config appplatform.vmware.com/config=runtime-config`

Final configmap looks like:

```
$ kubectl -n vmware-system-appplatform-operator-system get configmaps -oyaml
apiVersion: v1
items:
- apiVersion: v1
  data:
    AddSampleService: "true"
  kind: ConfigMap
  metadata:
    creationTimestamp: "2020-06-10T23:02:39Z"
    labels:
      appplatform.vmware.com/config: runtime-config
    name: psp-config
    namespace: vmware-system-appplatform-operator-system
    resourceVersion: "113488"
    selfLink: /api/v1/namespaces/vmware-system-appplatform-operator-system/configmaps/psp-config
    uid: ba59eba1-19cb-44db-bb38-7b5f9a7e21ba
kind: List
metadata:
  resourceVersion: ""
  selfLink: ""
```

## Building Sample Operator: <a id="building_sample_operator"></a>

### Pre Requisites: 
* Ensure `vendor` directory should be present before running `make generate manager` command below
* kubebuilder (with kube-apiserver)
* kubectl version should include both client and server details without any error

### Steps:
1. Fork the repo [Sample Code Repo](https://gitlab.eng.vmware.com/cdickmann/wcp-sample-persistentservice) and clone the forked repo in `$HOME/go/src/gitlab.eng.vmware.com`
2. Set `GOPATH = $HOME/go/src/gitlab.eng.vmware.com/wcp-sample-persistentservice`
3. cd `$HOME/go/src/gitlab.eng.vmware.com/wcp-sample-persistentservice/src/wcp-sample-persistentservice`
4. `make generate manager`
5. `make docker-build docker-push IMG=sabu-persistence-service-docker-local.artifactory.eng.vmware.com/rshreesha-sample-operator:<label>`

## Pruning old docker images: <a id="docker_prune"></a>

To prune all the docker images that are more than 1 month older:

`docker images --no-trunc --format '{{.ID}} {{.CreatedSince}}' | grep ' months' | awk '{ print $1 }' | xargs docker rmi`

## Building WCPSVC <a id="build_wcpsvc"></a>

On the bora directory, run the following commands:
```
p4 sync
make PRODUCT=wcp wcpsvc-clean DBC_ENV=1
make PRODUCT=wcp wcpsvc-package DBC_ENV=1
```

## Development in VC(WCPSVC): <a id="wcpsvc"></a>

1. `p4 edit <filename>`
2. Make the changes
3. `p4 change` => Creates a p4 changelist, say **_xyz_**

**Compiling:**

Go to `bora` directory in DBC and run `make PRODUCT=wcp package DBC_ENV=1`

or

Trigger a job at https://wcp.svc.eng.vmware.com/view/Development/job/dev-build-wcpsvc/

**Testing:**

1. p4 shelve -fc **_xyz_**
2. Trigger a build in https://wcp.svc.eng.vmware.com/job/dev-integrate-wcp/ pipeline by specifying **_xyz_** in `SHELVED_CLN` parameter

If the pipeline doesn't take the `SHELVED_CLN` parameter, use the following approach:

```
gobuild sandbox queue wcp --branch=main --changeset=abc --buildtype=beta --accept-defaults
=> sb-xyz
gobuild sandbox queue vcenter-all --branch=main --no-changeset --buildtype=beta --accept-defaults --component-build=wcp=sb-xyz
=> sb-pqr
```
For unit-test, refer [here](https://confluence.eng.vmware.com/display/WCP/Build+and+Run+Unit+Tests+for+WCP+Service+on+DBC#BuildandRunUnitTestsforWCPServiceonDBC-Buildrpmpackagetousewithload-wcp,test-wcp,etc.)

### Unit testing `wcpsvc` change:
```
run make PRODUCT=wcp wcpsvc-build DBC_ENV=1 
vmon-cli --stop wcp
scp the binary over to the /usr/lib/vmware-wcp/ location on VC 
vmon-cli --start wcp
```

For `wcp-agent` related changes, refer https://confluence.eng.vmware.com/pages/viewpage.action?pageId=397117320


## Updating Sample Recommended Image in Artifactory <a id="update_sample"></a>

* Download recommended-image:

`docker pull sabu-persistence-service-docker-local.artifactory.eng.vmware.com/sample-operator:recommended-image`

* Copy recommended-image to recommended-image-backup:

`docker image tag sabu-persistence-service-docker-local.artifactory.eng.vmware.com/sample-operator:recommended-image sabu-persistence-service-docker-local.artifactory.eng.vmware.com/sample-operator:recommended-image-backup`

* Push docker image to artifactory:

`docker push sabu-persistence-service-docker-local.artifactory.eng.vmware.com/sample-operator:recommended-image-backup`

* Make, tag and push to recommended-image:

`make generate manager docker-build docker-push IMG=sabu-persistence-service-docker-local.artifactory.eng.vmware.com/sample-operator:recommended-image`