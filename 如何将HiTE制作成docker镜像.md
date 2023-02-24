# 1. 将HiTE制作成docker镜像

## 1.1 在docker hub上注册一个账号
## 1.2 在docker hub上新建一个仓库，如kanghu/hite
## 1.3 在linux终端上运行docker login进行登录

```text
cd HiTE/
# run docker build
# docker tag名称用户名应保持一致，如都为kanghu
docker build -t kanghu/hite:2.0.3 .

docker push kanghu/hite:2.0.3
```



