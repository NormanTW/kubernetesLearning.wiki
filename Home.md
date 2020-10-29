this is my first git document !! and, it's start to record my kube-life
好吧... 利用這個帳號，開始記錄我的Kube人生吧

第一.. 用CentOS 7 裝kubernetes 真的比 ubuntu 麻煩很多.
我現在就遇到...Master ready, 但Worker Node 加入後都是NotReady 的..
而且，我先前做了..排除了很久... 結果(早就..劃長)發現MS SQL BDC 在ubuntu上安裝很簡單..很順利...
現在又要回頭在CentOS上建K8s.. 不要問我為什麼又不用ubuntu了... 組織政策..
來吧...回到我的問題...為什麼Worker Node 都是NotReady的..

使用 kubectl describe nodes node01 ，
CNI 用的是Flannel ， 但狀態是 False ( NetworkUnavailable )
在MemoryPressure、DiskPressure、PIDPressure，出現 NodeStatusUnknown   Kubelet stopped posting node status.
![](https://github.com/NormanTW/kubernetesLearning/blob/main/2020-10-29_172746.png)

還要怎麼分析呢...(旁邊劃圈圈..)