
## :: Semantic Version
- MAJOR , MINOR and Patch

## :: Docker
- digest is same if image is same `(immutable)`
- tags are not immutable `(mutable)`
- **--no-cache** to ignore the cache to build an image
- After running in detached mode we can use docker logs to observe the logs
- Containers are `immutable` (View Only)
  

## Debug Container
- To debug containers must have a **Shell**
```bash

docker exec -it container_id /bin/bash

```

## Volume 
- During dev u can use the local file system to mount it to running container to override the container file system 
- Any changes to local system can be reflected in the docker container 

## Resource Limit
- Launch time pe we want to restrict the resources containers use coz by default all use the same resources 
- `-m` flag (memory) to limit the resources during running a container

>Note: VCPU


```shell
docker stats -f cont_id

--cpus="0.1"

#1 cpu = 1000m

```

## Build for multi platforms

```shell

docker buildx create --name=rishab_builder  --use

docker buildx ls

# If you want to push the image then while building image add --push flag

```

