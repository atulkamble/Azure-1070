# 🐳 Dockerizing a Python Hello World Application

This lab demonstrates how to:

* Create a **Python application**
* Build a **Docker image**
* Push the image to **Docker Hub**
* Run the container

---

# 1️⃣ Create Project Directory

Create a new directory for the project.

```bash
mkdir project
cd project
pwd
ls
```

Your working directory will look like:

```
~/project
```

---

# 2️⃣ Create Python Application

Create a Python file.

```bash
touch helloworld.py
```

Verify the file:

```bash
ls
```

Edit the file:

```bash
nano helloworld.py
```

Add the following code:

```python
print("hello world")
```

Verify the file contents:

```bash
cat helloworld.py
```

---

# 3️⃣ Install Tree Utility (Optional)

Tree helps visualize directory structures.

Install:

```bash
sudo apt install tree -y
```

View structure:

```bash
tree
```

Example output:

```
.
└── project
    └── helloworld.py
```

---

# 4️⃣ Install Python (if needed)

Check Python version:

```bash
python --version
```

If Python command is missing:

```bash
sudo apt install python-is-python3 -y
```

---

# 5️⃣ Run Python Program

Execute the script:

```bash
python helloworld.py
```

Expected output:

```
hello world
```

---

# 6️⃣ Create Dockerfile

Create a Dockerfile.

```bash
touch Dockerfile
```

Edit the file:

```bash
nano Dockerfile
```

Add the following configuration.

```dockerfile
FROM python:latest

WORKDIR /app

COPY helloworld.py .

CMD ["python","helloworld.py"]
```

---

# 7️⃣ Verify Project Structure

Check project files:

```bash
ls
```

Expected structure:

```
project
 ├── helloworld.py
 └── Dockerfile
```

---

# 8️⃣ Build Docker Image

Build Docker image.

```bash
docker build -t atuljkamble/helloworldpython:latest .
```

Verify image:

```bash
docker images
```

Example output:

```
REPOSITORY                      TAG       IMAGE ID
atuljkamble/helloworldpython    latest    xxxxxx
```

---

# 9️⃣ Push Image to Docker Hub

Login to Docker Hub.

```bash
docker login
```

Push image.

```bash
docker push atuljkamble/helloworldpython
```

---

# 🔟 Run Docker Container

Run container from image.

```bash
docker run atuljkamble/helloworldpython
```

Expected output:

```
hello world
```

---

# 📂 Final Project Structure

```
project
├── helloworld.py
└── Dockerfile
```

---

# 📦 Dockerfile Explanation

| Instruction                      | Purpose                                  |
| -------------------------------- | ---------------------------------------- |
| `FROM python:latest`             | Uses official Python base image          |
| `WORKDIR /app`                   | Sets working directory inside container  |
| `COPY helloworld.py .`           | Copies Python script to container        |
| `CMD ["python","helloworld.py"]` | Runs Python script when container starts |

---

# 🧠 Key Learning Points

* How to create a **Python application**
* How to write a **Dockerfile**
* How to **build Docker images**
* How to **push images to Docker Hub**
* How to **run containers**

---

# 🚀 Result

You successfully created and deployed a **containerized Python application using Docker**.

---
