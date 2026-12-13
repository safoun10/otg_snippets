# Emergency MSYS2 + GCC Setup Guide

## 1. Install MSYS2
1. Download installer from [msys2.org](https://www.msys2.org/).
2. Run installer -> Keep default path `C:\msys2` -> Finish with **"Run MSYS2 now"** checked.

## 2. Install GCC Toolchain
In the MSYS2 terminal, run this exact command:
```bash
pacman -S --noconfirm mingw-w64-ucrt-x86_64-toolchain
```
*(Press Enter if asked to select packages).*

## 3. Add to Windows PATH
1. Press `Win + R`, type `systempropertiesadvanced`, hit Enter.
2. Click **Environment Variables...**.
3. Under **System variables**, select `Path` -> click **Edit...**.
4. Click **New** -> paste: `C:\msys2\ucrt64\bin`
5. Click **OK** on all windows.

## 4. Verify in CMD
Open Command Prompt (`Win + R` -> `cmd` -> Enter) and run:
```cmd
g++ --version
```

## 5. Configure VS Code (Detailed Setup)

### Step 5.1: Install Code Runner
1. Open VS Code.
2. Open the Extensions view by pressing `Ctrl + Shift + X` (or click the four-squares icon on the left sidebar).
3. In the search bar at the top, type `Code Runner`.
4. Locate **Code Runner** (created by *Jun Han*) and click the blue **Install** button.

---

### Step 5.2: Change Visual Settings (UI Settings)
1. Open VS Code Settings by pressing `Ctrl + ,` (or go to **File** -> **Preferences** -> **Settings**).
2. **Enable Terminal Execution (Required for inputs like `cin` / `scanf`):**
   - In the top search bar, search for: `code-runner.runInTerminal`
   - Look for **Code-runner: Run In Terminal** in the results.
   - **Check the box**. *(Why: Without this, Code Runner opens an "Output" tab which is read-only, making it impossible to type inputs into your code).*
3. **Enable Auto-Save Before Running:**
   - In the search bar, search for: `code-runner.saveFileBeforeRun`
   - Look for **Code-runner: Save File Before Run**.
   - **Check the box**. *(Why: Ensures VS Code compiles your latest changes instead of running an old unsaved file).*

---

### Step 5.3: Update Configuration File (JSON Settings)
1. Press `Ctrl + Shift + P` to open the Command Palette.
2. Type `Preferences: Open User Settings (JSON)` and press **Enter**.
   *(Make sure to select the option that ends with **(JSON)**, not the standard UI).*
3. A file named `settings.json` will open.
4. **Locate your settings object:**
   - If the file is empty except for `{ }`, paste the snippet below inside the curly braces.
   - If you already have existing settings, add a comma `,` to the last item before pasting this block.

```json
"code-runner.executorMap": {
    "cpp": "cd $dir && g++ -O2 -std=c++17 $fileName -o$fileNameWithoutExt && $dir$fileNameWithoutExt",
    "c": "cd $dir && gcc -O2 $fileName -o$fileNameWithoutExt && $dir$fileNameWithoutExt"
}
```

## 6. Run Code
Open your C/C++ file and press `Ctrl + Alt + N` to compile and run.

---

## Emergency Online IDEs (If Setup Fails)
- **CodeChef:** https://www.codechef.com/cpp-online-compiler
- **Programiz:** https://www.programiz.com/cpp-programming/online-compiler/