\# Docker Mini Project



This project runs a simple HTML website using Docker and Nginx.



\## How to run



```bash

docker build -t my-web .

docker run -d -p 8080:80 my-web



Then open:

http://localhost:8080





\---



\# 📸 Step 5: (Optional) Screenshots Folder



Create folder:





screenshots/





Add:

\- code screenshot

\- browser output screenshot



\---



\# 🚀 Step 6: Run Project Locally (IMPORTANT)



Open terminal inside folder:



\### Build image:

```bash

docker build -t my-web .

Run container:

docker run -d -p 8080:80 my-web

Open browser:

http://localhost:8080

