<<<<<<< HEAD
# 🐧 Unix Shell Simulator

A modern interactive web-based Linux terminal simulator that provides a browser-based Unix shell experience with real command execution.

![Terminal Demo](https://img.shields.io/badge/Shell-Linux-blue) ![Web](https://img.shields.io/badge/Interface-Web%20Based-green) ![OS](https://img.shields.io/badge/Project-OS%20PBL-orange)

## ✨ Features

- **Built-in Commands**: `date`, `pwd`, `cd`, `mkdir`, `touch`, `cat`, `echo`
- **Interactive Commands**: `greet`, `roll`, `joke`, `about`, `help`
- **Advanced Features**: Input/output redirection, command piping, background execution
- **Modern UI**: Glassmorphism design, glowing effects, responsive layout
- **Real-time Execution**: Web-based interface with C backend

## 🛠️ Tech Stack

- **Backend**: C (HTTP server, process management)
- **Frontend**: HTML5, CSS3, JavaScript
- **Networking**: Socket programming
- **OS Concepts**: Fork/exec, pipes, process management

## 🚀 Quick Start

### Prerequisites
- GCC compiler
- WSL (Windows) or Linux environment
- Web browser

### Compilation & Execution
```bash
# Compile the project
gcc -c shell.c
gcc -c server.c
gcc server.o shell.o -o webshell

# Run the server
./webshell
=======
# unix-shell-simulator
A modern interactive web-based Linux terminal simulator built with C backend and HTML/CSS/JS frontend
>>>>>>> 2807c234e1c46d999ba18f0683aa62c4e2c8f93d
