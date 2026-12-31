# System Update History

Only changes that affect how you use the system are listed here (internal configuration changes and maintenance work are not included). Items marked "rolling out" take effect on each compute node as it is restarted.

## January 2027

### 2027-01-01

- **\[System\]** Started updating the GPU driver on the compute nodes to the 620 series (supporting CUDA 13.5) (rolling out).
- **\[Slurm\]** Changed how memory is allocated to jobs. A 1-GPU job can use up to 220 GB of CPU memory and about 180 GB of GPU memory. Submit jobs that need more than 220 GB of CPU memory with 2 GPUs. For details, see [Job Resources](resources.md#memory).
- **\[Slurm\]** Changed the supported GPU counts to 1, 2, and multiples of 4. Submit jobs that ran on 3 GPUs with 2 or 4 GPUs.

## December 2026

### 2026-12-30

- **\[Slurm\]** Fixed an issue where repeatedly connecting by SSH to a compute node running your job could cause the second and later connections to stop responding (rolling out).

### 2026-12-28

- **\[Software\]** Removed XPMEM, the mechanism for sharing memory between processes on a node, because it caused node failures and was not stable (rolling out).

### 2026-12-27

- **\[Generative AI\]** Started offering the new model `glm-5.4`. It accepts image input.
- **\[Slurm\]** Updated Slurm to the 26.11 series (rolling out).

### 2026-12-26

- **\[Generative AI\]** Addressed an issue where `qwen3.6-35b` could stop returning responses. Responses are also generated faster.

### 2026-12-24

- **\[System\]** Updated the node kernel to 7.0.0-1028-nvidia-64k (rolling out). There is no change to how you use the system.

### 2026-12-19

- **\[Generative AI\]** Reduced the time before `kimi-k3.1-pro` starts responding when the same long text is input repeatedly.

### 2026-12-16

- **\[Generative AI\]** Started offering the new model `deepseek-v4.1-flash-1214`. It accepts image input.

### 2026-12-15

- **\[Slurm\]** Set the maximum number of nodes per job to 64 nodes (256 GPUs).

### 2026-12-14

- **\[Slurm\]** Jobs that fail to start because of a problem on the node side are now automatically rerun on other nodes instead of being held.

### 2026-12-11

- **\[Slurm\]** Fixed an issue where the start of jobs using many nodes could keep being delayed by smaller jobs submitted later.

### 2026-12-09

- **\[System\]** Updated the node kernel to 7.0.0-1027-nvidia-64k (rolling out). There is no change to how you use the system.

### 2026-12-01

- **\[Slurm\]** Jobs that can no longer start because a job they depend on failed are now automatically canceled.

## November 2026

### 2026-11-27

- **\[Generative AI\]** Fixed an issue where requests containing images to `kimi-k3.1-pro` failed with the Responses API (`/v1/responses`).

### 2026-11-25

- **\[Generative AI\]** Increased the cache capacity of `glm-5.3`.

### 2026-11-20

- **\[Software\]** Added NVIDIA HPC SDK 26.11 as `nvhpc/26.11` and other modules. The default version remains 26.3.

### 2026-11-09

- **\[Storage\]** Changing the capacity of a group area now also changes its file count limit automatically.

### 2026-11-06

- **\[System\]** Updated the node kernel to 7.0.0-1025-nvidia-64k (rolling out). There is no change to how you use the system.

### 2026-11-05

- **\[Generative AI\]** Started offering the new model `kimi-k3.1-pro`. It accepts image input.

### 2026-11-03

- **\[Portal\]** Added Storage and usage alert screens to "Project management" for project representatives and sub-representatives. The capacity of a group area is now changed under Storage in "Project management".
- **\[Portal\]** Made the daily usage graph easier to read.

### 2026-11-01

- **\[System\]** Updated the node kernel to 7.0.0-1024-nvidia-64k (rolling out). There is no change to how you use the system.

## October 2026

### 2026-10-27

- **\[Portal\]** Added the public "Getting Started" page (eligibility, projects and roles, application process, fees, and more).

### 2026-10-26

- **\[Portal\]** The portal top page and news can now be viewed without logging in. The public pages "System Overview" and "About RIKYU" were also added.
- **\[Software\]** Added the OpenSSL development files (libssl-dev) to the nodes (rolling out).

### 2026-10-25

- **\[Generative AI\]** Started offering the new model `deepseek-v4.1-flash-1017`. It accepts image input. `deepseek-v4.1-flash` remains available.

### 2026-10-06

- **\[Portal\]** You can now register SSH public keys on the portal.

### 2026-10-04

- **\[Slurm\]** Fixed an issue where jobs using more than 24 nodes could not be submitted, and an issue where those jobs were delayed before starting.

### 2026-10-01

- Stated that storage and the generative AI service are free of charge for the time being.

## September 2026

### 2026-09-28

- **\[Software\]** Added CUDA Toolkit 13.4 as the `cuda/13.4` module and NVIDIA HPC SDK 26.9 as `nvhpc/26.9` and other modules. The default versions are unchanged.

### 2026-09-12

- **\[Generative AI\]** Started offering the new model `deepseek-v4.1-flash`. It accepts image input.

### 2026-09-04

- **\[Portal\]** The portal now shows notices about outages and maintenance on every page.

### 2026-09-02

- **\[Generative AI\]** Started offering the new model `glm-5.3`.

## August 2026

### 2026-08-27

- **\[Generative AI\]** Started offering the new model `glm-5.3-flash`. It accepts image input.

### 2026-08-26

- **\[Software\]** Added the CUDA Toolkit as the `cuda` module (12.9, 13.2, and 13.3; `module load cuda` loads 13.2).
- **\[Software\]** Added XPMEM, a mechanism for sharing memory between processes on a node. Collective communication is faster (applied to all nodes).

### 2026-08-25

- **\[Generative AI\]** Started offering the new model `qwen3.8-27b`. It accepts image input.
- **\[Account\]** Added information that accounts beginning with `ea`, issued during Early Access Phase 1, will be deleted on September 14, 2026.

### 2026-08-20

- **\[System\]** Started updating the node kernel to the 7.0 series (7.0.0-1016-nvidia-64k). Trial operation has started on some of the compute nodes first, and it will be rolled out to all nodes if no problems are found. There is no change to how you use the system.

### 2026-08-17

- **\[Software\]** Added the GPU video decode/encode runtime (NVDEC/NVENC) to the nodes (applied to all compute nodes).
- **\[Software\]** Fixed an issue where `ping` could not be run (applied to all nodes).

### 2026-08-15

- **\[Software\]** Fixed an issue where environment initialization (`/etc/profile.d`, the `module` command, and so on) did not run when zsh was selected as the login shell (rolling out).

### 2026-08-11

- **\[Generative AI\]** Expanded the KV cache capacity of `kimi-k3` by about 2.9 times. Responses are faster when a conversation with a long context is continued or resumed.
- **\[Slurm\]** Fixed an issue where interrupting GPU profiling (Nsight Compute) could leave the GPU clocks locked and degrade the performance of subsequent jobs. The clocks are now reset automatically when a job ends.

### 2026-08-06

- **\[Software\]** Added zsh to all nodes. It is available as an alternative login shell (rolling out).

### 2026-08-04

- **\[Software\]** Added rclone (all nodes) and FUSE (login nodes) (rolling out).

## July 2026

### 2026-07-29

- **\[Generative AI\]** Expanded the context length of `kimi-k2.6` to 256K tokens. Together with this, tiered KV caching has made responses much faster when a conversation with a long context is continued or resumed.

### 2026-07-28

- **\[Generative AI\]** Started offering the new model `kimi-k3`.

### 2026-07-18

- **\[System\]** Updated the kernel on all nodes to 6.17.0-1026-nvidia-64k. There is no change to how you use the system.

### 2026-07-17

- **\[Portal\]** The top page of the RIKYU Portal now shows a list of the projects you belong to (the correspondence between group ID and project name).

### 2026-07-16

- **\[Storage\]** The capacity (quota) of `/data1` can now be changed as a self-service operation from the RIKYU Portal (a reduction takes effect after it is scheduled).

### 2026-07-15

- **\[Software\]** Installed NVIDIA HPC SDK 26.5 under `/shared` (selectable with `module`). The default MPI settings have also been improved.

### 2026-07-13

- **\[Generative AI\]** Removed `glm-5.2-1m`, the model for long contexts, from the model list. Input longer than 200K tokens is routed automatically from `glm-5.2` to the long-context engine, so there is no need to choose between models.
- **\[Generative AI\]** Fixed an issue where sending very long input resulted in an HTTP 413 error.

### 2026-07-12

- **\[Portal\]** Added a path to the account security settings and a link to the support site in the RIKYU Portal.

### 2026-07-11

- **\[Slurm\]** If you belong to multiple projects, `-A PROJECT` (explicitly specifying the project) is now required when you submit a job. A submission without it is rejected with a message (this prevents charges from going to the wrong project; if you belong to only one project, it can still be omitted as before).

### 2026-07-10

- **\[Generative AI\]** Ended service for `glm-5.1` and moved to `glm-5.2`.
- **\[Generative AI\]** Expanded the context length of `glm-5.2` to 256K, and input longer than 200K tokens is now routed automatically to the long-context engine (up to 1M).
- **\[Portal\]** Added explanations of how to use it, the endpoint to connect to, and points to note on the API key creation screen.
