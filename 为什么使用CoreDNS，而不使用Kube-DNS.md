Kubernetes1.11引入CoreDNS作为可选项，在1.13中即作为默认DNS Server，Kubernetes的安装工具Kubeadm中当前默认使用CoreDNS作为DNS Server。

# Kube-DNS有哪些问题

- 三部分组成：kubedns、dnsmasq、sidecar


# CoreDNS的特点和优势

- Customizable DNS entries in and out of the cluster domain
- Simple, Single executable and process
- It’s also written in Go making it memory-safe.



# 部署CoreDNS

- REVERSE_CIDRS
- FEDERATIONS
- UPSTREAMNAMESERVER
- STUBDOMAINS

# 参考

1. [https://kubernetes.io/blog/2018/07/10/coredns-ga-for-kubernetes-cluster-dns/](https://kubernetes.io/blog/2018/07/10/coredns-ga-for-kubernetes-cluster-dns/)
2. [https://kubernetes.io/blog/2018/12/03/kubernetes-1-13-release-announcement/](https://kubernetes.io/blog/2018/12/03/kubernetes-1-13-release-announcement/)