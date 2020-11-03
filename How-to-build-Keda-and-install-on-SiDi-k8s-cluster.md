## Introduction
This document is a guide to support developers in build Keda project and deploy on SiDi k8s cluster.

## Requirements
* [Go](https://golang.org/doc/install) installed
* Operator SDK Framework installed

### Installing Operator SDK Framework
Since this project is using [Operator SDK Framework](https://github.com/operator-framework/operator-sdk), you need to make sure that you have installed the right version. In this document, we are going to use/set the version v1.0.1. To check the current version used for KEDA check the `RELEASE_VERSION` in this link: [tools/build-tools.Dockerfile](https://github.com/kedacore/keda/blob/master/tools/build-tools.Dockerfile).

Type the following commands to install operator sdk:

```
RELEASE_VERSION=v1.0.1
curl -LO https://github.com/operator-framework/operator-sdk/releases/download/${RELEASE_VERSION}/operator-sdk-${RELEASE_VERSION}-x86_64-linux-gnu
curl -LO https://github.com/operator-framework/operator-sdk/releases/download/${RELEASE_VERSION}/operator-sdk-${RELEASE_VERSION}-x86_64-linux-gnu.asc
gpg --keyserver keyserver.ubuntu.com --recv-key 0CF50BEE7E4DF6445E08C0EA9AFDE59E90D2B445
gpg --verify operator-sdk-${RELEASE_VERSION}-x86_64-linux-gnu.asc
chmod +x operator-sdk-${RELEASE_VERSION}-x86_64-linux-gnu
mkdir -p /usr/local/bin/
cp operator-sdk-${RELEASE_VERSION}-x86_64-linux-gnu /usr/local/bin/operator-sdk
rm operator-sdk-${RELEASE_VERSION}-x86_64-linux-gnu
```
> Note: make sure that you have GOPATH set

## Building Keda locally

After cloned Keda repository from sidilabs, go to the root of the source code and type "make build" to build Keda locally.
```
cd keda
make build
```

### Some issues that you can find during building

If the build process fails due to some "checksum mismatch" errors, make sure that GOPROXY and GOSUMDB environment variables are set properly. With Go installation on Fedora, for example, it could happen they are wrong.

```
go env GOPROXY GOSUMDB
direct
off
```

If not set properly you can just run.

```
go env -w GOPROXY=https://proxy.golang.org,direct GOSUMDB=sum.golang.org
```

## Deploying on SiDi k8s cluster
After doing your changes on code, you can deploy to SiDi k8s cluster. Do the following:

1. Build and publish on Docker Hub images with your changes, `IMAGE_REPO` should point to your repository and `VERSION` the version you want to deploy.
```
IMAGE_REPO=mendessidi VERSION=0.0.1 make publish
```
2. Create a deployment
```
kubectl create deployment custom-keda --image=mendessidi/keda:0.0.1 -n m-mendes
```
3. Check Pods
```
kubectl get po -n m-mendes
```
> Note: Make sure you are using your own personal namespace using the flag -n
