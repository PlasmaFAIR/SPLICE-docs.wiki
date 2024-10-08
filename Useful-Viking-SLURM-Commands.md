Running a jobscript:

```bash
sbatch jobscript.job
```

Review running jobs:

```bash
squeue -u $USER
```

Review completed jobs:

```bash
sacct -j JOB_ID
```

Delete running jobs:

```bash
scancel JOB_ID
```

Running interactive bash terminal that has more resources (meaning it's faster to run python scripts!) for 8 hours:

```bash
srun --time=08:00:00 --partition=interactive --pty /bin/bash
```

Reconnect using:

```bash
sattach JOB_ID.0
```
