Here are some of the programs that MICAS requires for it to function correctly. I have listed down the steps needed to get up and running with MICAS service as well.

**Steps to get MICAS up and running**

**SOFTWARE REQUIRED**
1. [Centrifuge](https://ccb.jhu.edu/software/centrifuge/index.shtml)
2. [Celery](https://docs.celeryproject.org/en/stable/getting-started/introduction.html)
3. [Conda](https://docs.conda.io/en/latest/)
4. [Redis](https://redis.io/)
5. [Dustmasker](https://www.ncbi.nlm.nih.gov/IEB/ToolBox/CPP_DOC/lxr/source/src/app/dustmasker/) (or as part of NCBI C++ toolkit)
6. [NodeJS](https://nodejs.org/en/)

<details>
  <summary>SETTING UP THE BACKEND FLASK SERVER</summary>

1. Activate the right conda environment:
```bash 
conda activate micas_env
```

2. Start up the Flask app
```bash
python server/micas.py
```
This hosts the back-end on http://127.0.0.1:5000
</details>

---

<details>
  <summary>SETTING UP THE DIRECTORIES</summary>

1. Create the main directory to hold all the other micas directories.
```bash 
mkdir Files-MICAS
```

2. Create a directory to hold MICAS database related files
```bash
mkdir -p Files-MICAS/micas_data
```

3. Create a directory to hold MinION reads data. 
```bash
mkdir -p Files-MICAS/minion_data
```
</details>

---

<details>
  <summary>START REDIS SERVER & CELERY WORKER</summary>

1. Start the Redis server for messaging between Python and Celery
```bash 
redis-server
```

2. Start Celery Worker for given tasks
```bash
cd server/app/main/utils
celery -A tasks worker --loglevel=INFO
```
</details>

---