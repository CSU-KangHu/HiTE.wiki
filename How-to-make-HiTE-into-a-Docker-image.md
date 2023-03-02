# make docker image
1. Register an account on docker hub.
2. Create a new repository on docker hub, such as kanghu/hite.
3. Run `docker login` on the linux terminal to log in.
4. Write [Dockerfile](https://github.com/CSU-KangHu/HiTE/blob/master/Dockerfile).
5. Generate docker image.
```sh
cd HiTE/
# run docker build
# The docker tag name and user name should be consistent, such as kanghu
# If the code changes, you need to add --no-cache
docker build -t kanghu/hite:2.0.3 . 

docker push kanghu/hite:2.0.3
```

# Run docker
run HiTE with singularity:

`
singularity run -B /home/hukang:/home/hukang,/homeb/hukang:/homeb/hukang --pwd /HiTE/ReferenceMode HiTE.sif python main.py --genome /home/hukang/EDTA/krf_test/cb/GCF_000004555.2_CB4_genomic.fna --thread 40 --outdir /homeb/hukang/KmerRepFinder_test/library/test/cb5
`

run HiTE with docker:

`
docker run -v /home/hukang:/home/hukang -v /homeb/hukang:/homeb/hukang kanghu/hite:2.0.3 python main.py --genome /home/hukang/EDTA/krf_test/cb/GCF_000004555.2_CB4_genomic.fna --thread 20 --outdir /homeb/hukang/KmerRepFinder_test/library/test/cb3
`

# docker common commands
1. docker run [-v /home/hukang:/home/hukang] -it ${IMAGE ID} /bin/bash