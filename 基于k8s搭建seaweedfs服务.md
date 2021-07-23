# 修改相关ip
将[k8s/seaweedfs](https://github.com/cenxi/seaweedfs/tree/master/k8s/seaweedfs)文件夹下载下来
1. 修改[mysql-deployment.yaml](https://github.com/cenxi/seaweedfs/blob/master/k8s/seaweedfs/templates/mysql-deployment.yaml)的externalIPs
2. 修改[master-service.yaml](https://github.com/cenxi/seaweedfs/blob/master/k8s/seaweedfs/k8s/seaweedfs/templates/master-service.yaml)的externalIPs
3. 修改[volume-service.yaml](https://github.com/cenxi/seaweedfs/blob/master/k8s/seaweedfs/k8s/seaweedfs/templates/volume-service.yaml)的externalIPs(若有安装rancher，不建议用rancher所在机器ip,因为8080端口冲突)
4. 修改[volume1-service.yaml](https://github.com/cenxi/seaweedfs/blob/master/k8s/seaweedfs/templates/volume1-service.yaml)的externalIPs(若有安装rancher，不建议用rancher所在机器ip,因为8080端口冲突)
5. 修改[filer-service.yaml](https://github.com/cenxi/seaweedfs/blob/master/k8s/seaweedfs/templates/filer-service.yaml)的externalIPs
6. 修改[s3-service.yaml](https://github.com/cenxi/seaweedfs/blob/master/k8s/seaweedfs/templates/s3-service.yaml)的externalIPs
# 给节点添加标签
* master服务所在节点添加label-->sw-backend:true
* volume服务所在节点添加label-->sw-volume:true
* volume1服务所在节点添加label-->sw-volume1:true
# 初始化mysql
当mysql服务启动后，运行[sw_database.sql](https://github.com/cenxi/seaweedfs/blob/master/k8s/sql/sw_database.sql)脚本，初始化数据
# 启动服务
创建命名空间weed<br>
进入到seaweedfs目录，执行如下命令
```bash
helm install seaweed-test . --namespace=weed
```

