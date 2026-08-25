## First steps
- Verify that there are not running docker or nvflare instances. (also do this after runs to make sure that the jobs aren't intersecting)

```bash
ps -ef | grep docker
ps -ef | grep nvflare
```

- As per [README.md](README.md), install NVFlare locally by running `pip install -e .[dev,PT]` from the main NVFlare directory.
    - If running on macOS or aarch64 systems, use `pip install -e .[dev_mac,PT]`.
 
<!-- obligatory comment to fix list formatting issues -->

- **All the following steps should be performed from the `./examples/docker/` directory**.
<!-- howdy there cowboy -->

- Build the docker images
  - NOTE: update the [Dockerfile.nvflare-job](Dockerfile.nvflare-job) (as mentioned above) so that it can run on non-x86 or -amd64 architectures.
<!-- howdy there cowboy -->

```bash
bash build-docker.sh
```

## Prepare Deployment
- Prepare the workspace for the deployment project
    - The workspace is created inside the local directory.
    - To change that, pass the `-w/--workspace` argument with your disired directory.
<!-- howdy there cowboy -->

```bash
nvflare provision -p project.yml
```

- Then, deploy the startup kits.
    - Testing out site-2 as a remote site. will try to add it in the job's `meta.json` file.
<!-- howdy there cowboy -->

```bash
nvflare deploy prepare \
  workspace/docker_test_project/prod_00/server \
  --config docker.yaml \
  --output workspace/docker_test_project/prepared/server
```
```bash
nvflare deploy prepare \
  workspace/docker_test_project/prod_00/site-1 \
  --config docker.yaml \
  --output workspace/docker_test_project/prepared/site-1
```
```bash
nvflare deploy prepare \
  workspace/docker_test_project/prod_00/site-2 \
  --config docker.yaml \
  --output workspace/docker_test_project/prepared/site-2
```

## Launching containers and running the job
- **HERE SOME SLIGHT CHANGES:**
    - Change the `meta.json` file in the job directory to include another remote client if need be.
<!-- howdy there cowboy -->

- Preferably in separate terminal windows, start the individual sessions:
```bash
cd /PATH/TO/NVFlare/examples/docker/workspace/docker_test_project/prepared/server && ./startup/start_docker.sh
```
```bash
cd /PATH/TO/NVFlare/examples/docker/workspace/docker_test_project/prepared/site-1 && ./startup/start_docker.sh
```
```bash
cd /PATH/TO/NVFlare/examples/docker/workspace/docker_test_project/prepared/site-2 && ./startup/start_docker.sh
```

- Start the FL job
```bash
nvflare job submit \
  -j jobs/hello-pt-docker \
  --startup-kit workspace/docker_test_project/prod_00/admin@nvidia.com
```

- ** If you run into `/var/tmp/nvflare/data errno 13: permission denied` problems, you will need to add the following changes to the dockerfiles and rebuild the images:**
```bash
RUN useradd --badname 1000
COPY cifar-10-python.tar.gz /var/tmp/nvflare/data/
RUN mkdir -p /var/tmp/nvflare && chmod -R 1777 /var/tmp/nvflare
```