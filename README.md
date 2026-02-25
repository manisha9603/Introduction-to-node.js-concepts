# 📘 Node.js Unit 2 — Study Guide
**Full Stack Development | Semester 4**

An interactive, self-contained HTML study guide covering the complete Unit 2 Node.js syllabus — with clear explanations, real code examples, analogies, and a built-in quiz.

---

## 📂 Files

| File | Description |
|------|-------------|
| `nodejs-unit2-guide.html` | Main interactive study guide (open in any browser) |
| `README.md` | This file |

---

## 🚀 How to Use

1. Download `nodejs-unit2-guide.html`
2. Open it in any web browser (Chrome, Firefox, Edge)
3. No internet or installation required — works fully offline

---

## 📚 Topics Covered

### 1. Introduction to Node.js
- What Node.js is and how it works
- Node.js vs Traditional Web Servers (Apache/PHP)
- Why Node.js is fast and scalable

### 2. Asynchronous Programming & Event-Driven Architecture
- Synchronous vs Asynchronous code (with output examples)
- How the Event Loop works
- EventEmitter — custom events with `.on()` and `.emit()`

### 3. Setting Up Node.js & npm
- Installing Node.js (step-by-step)
- Key npm commands (`init`, `install`, `uninstall`, `list`, etc.)
- Understanding `package.json`
- Using `require()` and `module.exports`

### 4. `fs` Module — File System
- `readFile()` / `readFileSync()`
- `writeFile()` / `appendFile()`
- `unlink()`, `rename()`, `access()`, `readdir()`

### 5. `http` Module — Web Server
- Creating a basic HTTP server
- Routing different URLs
- Serving HTML files using `http` + `fs` together

### 6. `path` Module — File Paths
- `path.join()`, `basename()`, `dirname()`, `extname()`
- `path.resolve()`, `path.parse()`
- `__dirname` and `__filename`

---

## ✅ Features

- 🧠 **Simple analogies** before every concept
- 💻 **Syntax-highlighted code** with expected terminal output
- 📊 **Comparison tables** (Node vs Traditional servers, npm commands)
- 🎯 **5-question interactive quiz** with instant feedback
- 📌 **Sticky navigation** to jump between sections

---

## 🛠️ Prerequisites

To practice the code examples, you need:

```bash
# Check if Node.js is installed
node --version   # should show v18+ or v20+
npm --version    # should show v9+
```

Download from: [https://nodejs.org](https://nodejs.org) (choose the **LTS** version)

---

## 🧪 Quick Test After Setup

```bash
# Create a test file
echo "console.log('Node works! 🚀')" > test.js

# Run it
node test.js
# Output: Node works! 🚀
```

---

## 📝 Exam Tips

- Know the difference between **sync** and **async** file methods
- Understand what the **Event Loop** does (very commonly asked)
- Remember: `require()` = import, `module.exports` = export
- `path.join()` is always safer than string concatenation for file paths
- `http.createServer()` takes a callback with `(req, res)` parameters

---

*Made for students of Full Stack Development, Sem 4 — Unit 2: Introduction to Node.js*
