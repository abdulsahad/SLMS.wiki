# How to Run the SLMS Project

## Project Structure

```
SLMS/
├── include/          ← Header files (.h)
│   ├── Admin.h
│   ├── Book.h
│   ├── Librarian.h
│   ├── Library.h
│   ├── Member.h
│   ├── Notification.h
│   ├── PasswordUtil.h
│   └── User.h
├── src/              ← Source files (.cpp)
│   ├── Admin.cpp
│   ├── Book.cpp
│   ├── Librarian.cpp
│   ├── Library.cpp
│   ├── Member.cpp
│   ├── Notification.cpp
│   ├── PasswordUtil.cpp
│   ├── User.cpp
│   └── main.cpp
├── obj/              ← Compiled object files (auto-generated)
├── Makefile
└── slms              ← Executable (after build)
```

## Prerequisites

| Requirement | macOS | Windows |
|-------------|-------|---------|
| C++ Compiler | g++ (comes with Xcode Command Line Tools) | g++ (via MinGW or MSYS2) |
| Make | make (comes with Xcode Command Line Tools) | make (via MinGW or MSYS2) |
| C++ Standard | C++17 | C++17 |

---

## macOS Setup & Run

### Step 1: Install Xcode Command Line Tools

Open **Terminal** and run:

```bash
xcode-select --install
```

A popup will appear — click **Install** and wait for it to finish.

### Step 2: Verify installation

```bash
g++ --version
make --version
```

Both commands should print version info without errors.

### Step 3: Clone the repository

```bash
git clone https://github.com/abdulsahad/SLMS.git
cd SLMS
```

### Step 4: Build the project

```bash
make
```

This compiles all source files and creates the `slms` executable.

### Step 5: Run the program

```bash
./slms
```

### Step 6: Clean build files (optional)

```bash
make clean
```

This removes all compiled `.o` files and the `slms` executable.

---

## Windows Setup & Run

### Step 1: Install MSYS2 (Recommended)

1. Download MSYS2 from [https://www.msys2.org](https://www.msys2.org)
2. Run the installer and follow the prompts
3. Open **MSYS2 UCRT64** terminal (from Start Menu)
4. Install the compiler and make:

```bash
pacman -S mingw-w64-ucrt-x86_64-gcc make
```

### Step 2: Add to System PATH

1. Open **Settings** → **System** → **About** → **Advanced system settings**
2. Click **Environment Variables**
3. Under **System variables**, find `Path` and click **Edit**
4. Click **New** and add: `C:\msys64\ucrt64\bin`
5. Click **New** again and add: `C:\msys64\usr\bin`
6. Click **OK** on all dialogs

### Step 3: Verify installation

Open **Command Prompt** or **PowerShell** and run:

```cmd
g++ --version
make --version
```

Both commands should print version info without errors.

### Step 4: Clone the repository

```cmd
git clone https://github.com/abdulsahad/SLMS.git
cd SLMS
```

### Step 5: Build the project

```cmd
make
```

This compiles all source files and creates `slms.exe`.

### Step 6: Run the program

```cmd
slms.exe
```

Or if using MSYS2 terminal:

```bash
./slms
```

### Step 7: Clean build files (optional)

```cmd
make clean
```

---

## Alternative: Build Without Make (Any OS)

If `make` is not available, you can compile manually with a single command:

**macOS / Linux:**
```bash
g++ -std=c++17 -Wall -Iinclude src/*.cpp -o slms
./slms
```

**Windows (Command Prompt):**
```cmd
g++ -std=c++17 -Wall -Iinclude src\*.cpp -o slms.exe
slms.exe
```

---

## Default Login Credentials

| Role | Username | Password |
|------|----------|----------|
| Admin | admin | admin123 |
| Librarian | librarian | lib123 |

Members must **Sign Up** (option 2 on the main menu) before logging in.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `g++: command not found` | Install Xcode CLI tools (macOS) or MSYS2 (Windows) |
| `make: command not found` | Install make via Xcode CLI tools or MSYS2 |
| `make: *** No targets specified` | Make sure you're in the SLMS root directory |
| Build errors about missing headers | Ensure you're in the folder that contains `Makefile`, `include/`, and `src/` |