

---

# 1️⃣ **Git – Merge two branches (`master` & `ui`)**

### 📂 Example

You have:

* `master` branch → backend logic
* `ui` branch → frontend changes

### ✅ Commands

```bash
# check current branch
git branch

# switch to master
git checkout master

# merge ui into master
git merge ui
```

### 🧠 If merge conflict occurs

Git will mark conflicts like:

```text
<<<<<<< HEAD
Master code
=======
UI code
>>>>>>> ui
```

### ✍️ Fix conflict manually → then:

```bash
git add .
git commit -m "Merged ui branch into master"
```

---

# 2️⃣ **Docker – NGINX Web App (Complete Working)**

## 📂 Structure

```
nginx-web/
├── Dockerfile
└── index.html
```

## `index.html`

```html
<!DOCTYPE html>
<html>
<body>
<h1>NGINX Web App Running</h1>
</body>
</html>
```

## `Dockerfile`

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
```

## Build & Run

```bash
docker build -t nginx-web .
docker run -d -p 8080:80 --name webapp nginx-web
```

👉 Open: **[http://localhost:8080](http://localhost:8080)**

---

# 3️⃣ **Shell Script – Calculator (switch case)**

```bash
#!/bin/bash

echo "Enter two numbers:"
read a b

echo "Choose operation:"
echo "1. Add"
echo "2. Subtract"
echo "3. Multiply"
echo "4. Divide"
read choice

case $choice in
1) echo "Result = $((a + b))" ;;
2) echo "Result = $((a - b))" ;;
3) echo "Result = $((a * b))" ;;
4) echo "Result = $((a / b))" ;;
*) echo "Invalid choice" ;;
esac
```

Run:

```bash
chmod +x calc.sh
./calc.sh
```

---

# 4️⃣ **Shell Script – Fibonacci Series**

```bash
#!/bin/bash

echo "Enter number of terms:"
read n

a=0
b=1

echo "Fibonacci series:"
for ((i=0;i<n;i++))
do
  echo -n "$a "
  c=$((a + b))
  a=$b
  b=$c
done
```

---

# 5️⃣ **Shell Script – Odd / Even**

```bash
#!/bin/bash

echo "Enter a number:"
read num

if (( num % 2 == 0 ))
then
  echo "Even Number"
else
  echo "Odd Number"
fi
```

---

## 🧠 Quick Exam Tips

| Topic        | Remember                            |
| ------------ | ----------------------------------- |
| Git merge    | Always merge **into target branch** |
| Docker nginx | HTML path = `/usr/share/nginx/html` |
| Shell calc   | `case` instead of if ladder         |
| Fibonacci    | Use temp variable                   |
| Odd/Even     | `% 2` logic                         |

---

If you want next:

* **menu-driven shell script**
* **Git rebase vs merge**
* **Docker volume + NGINX**
* **All shell scripts in one menu**

Just tell 🔥
