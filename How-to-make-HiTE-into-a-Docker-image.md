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
docker build -t kanghu/hite:3.3.3 . 

docker push kanghu/hite:3.3.3
```

# Run docker
run HiTE with singularity:

```sh
singularity run -B ${host_path}:${container_path} \
  --pwd /HiTE/ReferenceMode HiTE.sif \
  python main.py \
  --genome ${genome} \
  --thread ${thread} \
  --out_dir ${out_dir}
```

run HiTE with docker:

```sh
docker run -v ${host_path}:${container_path} kanghu/hite:3.3.3 \
  python main.py \
  --genome ${genome} \
  --thread ${thread} \
  --out_dir ${out_dir}
```

# docker common commands
1. docker run [-v /home/hukang:/home/hukang] -it ${IMAGE ID} /bin/bash