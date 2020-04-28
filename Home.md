# Learnings at VMware
### Logging into VC
```
ssh root@<VC-IP> '/usr/lib/vmware-wcp/decryptK8Pwd.py'
password: vmware
```
### For deleting the pod immediately:
```
kubectl delete pod <PODNAME> --grace-period=0 --force --namespace <NAMESPACE>
```
-------------------------------------------------------------------------------
### Tainting:
```
k taint nodes k8s-node-0627 my-taint=test:NoSchedule
k taint nodes k8s-node-0627 my-taint=test:NoExecute
```

### Removing Taints:
```
k taint nodes k8s-node-0627 my-taint:NoSchedule-
k taint nodes k8s-node-0627 my-taint:NoExecute-
```
-------------------------------------------------------------------------------
## Building File-share Testbed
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
# Building Spherelet:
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

## Unit Test Execution for Spherelert:
#### Compile
(use either `1` or `2` of the following)
1. `make tests`  to compile all tests 
2. `make /<absolute spherelet repopath>/build/publish/test.pkg.csi.node` to compile a specific test

#### Transferring the test binary to ESX host: (use one of the following methods)
 - mount your directory on the ESX host
 - copy it over into a datastore(/vmfs/volumes/(local/nfs))

#### Running the test
`./build/publish/test.pkg.csi.node -test.v` on the ESX host where the binary was copied. 




# Building External Provisioner:

```
# rshreesha @ rshreesha-a01 in ~/go/src/hatchway/mirrors_github_kubernetes-csi_external-provisioner# [12:36:17]
$ docker run -v `pwd`:/go/src/github.com/kubernetes-csi/external-provisioner -w /go/src/github.com/kubernetes-csi/external-provisioner -e CGO_ENABLED=0 -e GOOS=linux -e GOARCH=amd64 golang:1.11 sh -c 'go build -ldflags '\''-X main.version=v1.0.1_vmware.1-2-g84a1f31 -extldflags "-static" -w -s'\'' -o bin/csi-provisioner ./cmd/csi-provisioner'

# rshreesha @ rshreesha-a01 in ~/go/src/hatchway/mirrors_github_kubernetes-csi_external-provisioner# [12:39:42]
$ ls -lart bin
total 64640
drwxr-xr-x  29 rshreesha  staff       928 Mar 25 12:20 ..
drwxr-xr-x   3 rshreesha  staff        96 Mar 25 12:37 .
-rwxr-xr-x   1 rshreesha  staff  33094112 Mar 25 12:37 csi-provisioner

# rshreesha @ rshreesha-a01 in ~/go/src/hatchway/mirrors_github_kubernetes-csi_external-provisioner# [12:41:23] C:1
$ docker build -t shreesha21/prov:1d14ceb .
Sending build context to Docker daemon  157.1MB
Step 1/5 : FROM gcr.io/distroless/static:latest
latest: Pulling from distroless/static
9ff2acc3204b: Pull complete
Digest: sha256:c6d5981545ce1406d33e61434c61e9452dad93ecd8397c41e89036ef977a88f4
Status: Downloaded newer image for gcr.io/distroless/static:latest
 ---> e4d2a899b1bf
Step 2/5 : LABEL maintainers="Kubernetes Authors"
 ---> Running in 298d4f3030c9
Removing intermediate container 298d4f3030c9
 ---> c245a15f1799
Step 3/5 : LABEL description="CSI External Provisioner"
 ---> Running in 5ef2283b6e5b
Removing intermediate container 5ef2283b6e5b
 ---> 5b708bf41336
Step 4/5 : COPY ./bin/csi-provisioner csi-provisioner
 ---> 5c7d3b71c8be
Step 5/5 : ENTRYPOINT ["/csi-provisioner"]
 ---> Running in c8843d90f98f
Removing intermediate container c8843d90f98f
 ---> 3992a8a5a043
Successfully built 3992a8a5a043
Successfully tagged shreesha21/prov:1d14ceb

# rshreesha @ rshreesha-a01 in ~/go/src/hatchway/mirrors_github_kubernetes-csi_external-provisioner# [12:41:34]
$ docker push shreesha21/prov:1d14ceb
The push refers to repository [docker.io/shreesha21/prov]
3951290a3218: Pushed
0d1435bd79e4: Pushed
1d14ceb: digest: sha256:0fff39edc05ee836505253b4793a02eee1d4630395cd33cd8a808ce85806c6cf size: 738

# 
```

## Reverting multiple contiguous git commits into a single commit
The following example shows to undo top 4 commits in the local repository:
```
git revert --no-commit HEAD~4..HEAD
```
For Reverting random commits, refer https://www.youtube.com/watch?v=uVj9ut7mJgs