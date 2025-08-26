# Windows: Install Java (JDK) and Eclipse
### Part 1: Install Java (JDK)
1. Open your web browser (Chrome, Edge, etc.).
2. Go to this page: [https://adoptium.net](https://adoptium.net/).
3. Click **Latest LTS Release** (that’s Java 21).  
   - Installing Temurin 21 = installing Java 21
4. Click the **Windows x64 Installer** download button.
5. When the file finishes downloading, double-click it.
6. Keep clicking **Next** → **Next**  
   -  ![Step 1](Pasted%20image%2020250826102621.png)  
   - ![Step 2](Pasted%20image%2020250826102734.png)  
   - Set both of the red x's to also install
7. Click **Install**
8. When it’s done, click **Finish**.
### Part 2: Check if Java works
8. Click the **Start menu** → type `cmd` → press **Enter**.
9. In the black window, type:
    ```
    java -version
    ```
10. If you see something like `java version "21"...` then it worked!
### Part 3: Install Eclipse
11. Go to [https://eclipse.org/downloads](https://eclipse.org/downloads).
12. Click **Download x86_64** under “Eclipse Installer.”
    1. ![Eclipse Download](Pasted%20image%2020250826103032.png)  
    2. ![Eclipse Installer](Pasted%20image%2020250826103228.png)
13. When it downloads, double-click it.
14. In the installer, choose **Eclipse IDE for Java Developers**. 
15. Click **Install** → accept the license → wait for it to finish.
16. Click **Launch**.
17. Pick a folder for your “workspace” (where your projects go) → click **OK**.
    1. ![Workspace Setup](Pasted%20image%2020250826103811.png)  
    2. Click Exclude Eclipse IDE from being scanned -> **Proceed**

 Done!

---

# macOS: Install Java (JDK) and Eclipse

### Part 1: Install Java (JDK)

1. Open Safari (or Chrome).
2. Go to [https://adoptium.net](https://adoptium.net/).
3. Click **Latest LTS Release** (Java 21).
4. Click the **macOS (x64 or aarch64)** button.
    - If you have an Apple Silicon (M1/M2/M3 Mac), pick **aarch64**.
    - If you have an older Intel Mac, pick **x64**.
5. It will download a `.pkg` file. Double-click it.
6. Follow the steps: **Continue** → **Install** → type your Mac password if asked → **Finish**.
### Part 2: Check if Java works
7. Open **Terminal** (Spotlight search → type “Terminal”).
8. Type:
    ```
    java -version
    ```
9. If you see `java version "21"...` then it worked!
### Part 3: Install Eclipse
10. Go to [https://eclipse.org/downloads](https://eclipse.org/downloads).
11. Click the **macOS (x86_64 or aarch64)** download (same chip choice as before).
12. Open the downloaded file (a `.dmg` or `.tar`).
13. Drag **Eclipse Installer** into **Applications** (if it asks).
14. Open the **Eclipse Installer**.
15. Choose **Eclipse IDE for Java Developers**.
16. Click **Install** → accept the license → wait for it to finish.
17. Click **Launch**.
18. Pick a workspace folder → click **OK**.
Done!