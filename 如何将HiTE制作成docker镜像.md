# 1. 将HiTE制作成docker镜像

## 1.1 在docker hub上注册一个账号
## 1.2 在docker hub上新建一个仓库，如kanghu/hite
## 1.3 在linux终端上运行docker login进行登录

```text
cd HiTE/
# run docker build
# docker tag名称用户名应保持一致，如都为kanghu
docker build -t kanghu/hite:2.0.3 . (如代码发生改动，需要加上--no-cache)

docker push kanghu/hite:2.0.3
```

singularity命令：

`
singularity run -B /home/hukang:/home/hukang,/homeb/hukang:/homeb/hukang --pwd /HiTE/ReferenceMode HiTE.sif python main.py --genome /home/hukang/EDTA/krf_test/cb/GCF_000004555.2_CB4_genomic.fna --thread 40 --outdir /homeb/hukang/KmerRepFinder_test/library/test/cb5
`

docker命令：

`
docker run -v /home/hukang:/home/hukang -v /homeb/hukang:/homeb/hukang kanghucsu/hite:2.0.3 python main.py --genome /home/hukang/EDTA/krf_test/cb/GCF_000004555.2_CB4_genomic.fna --thread 20 --outdir /homeb/hukang/KmerRepFinder_test/library/test/cb3
`

