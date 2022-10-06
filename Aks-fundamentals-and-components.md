* Control plane: In Aks all the content which are present called as control plane.
* node pools: worker node* 
*Components of control plane:* 
container runtime docker : its command
1. Etcd:  its backend store
2. kube schduler: use o managed conatiner acros node
3. kube api-server: all worker node comunnicate to master node or etcd through kube- api server


* wokernode:
1. conatiner run time: like docker
2. kubelet: its agent responsible to see conatiner running on node. It communicate with kube-scduler
3. kubeproxy: it mainains netwk rule

![image](https://user-images.githubusercontent.com/104210700/194355323-0af472af-2520-4d04-99a5-4b0bdf2f9d4e.png)
