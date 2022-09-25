### ID (of the issue): CS-1 (bash: Permission denied)

**What (is the issue)?**

```
-bash: bin/confirm: Permission denied
```

<img width="960" alt="Screenshot 2022-09-25 at 14 53 54" src="https://user-images.githubusercontent.com/22632866/192142100-cc55a4d2-3390-4605-95a2-f609f20a978c.png">

**When (does it happen)?**

When executing any new file from `bin` folder for the first time.
 
**How (to resolve it)?**

Run a command like the following:
```bash
chmod +x bin/confirm
```

<img width="960" alt="Screenshot 2022-09-25 at 14 40 38" src="https://user-images.githubusercontent.com/22632866/192141677-51c91d28-eb8f-473d-bd83-44a69a5cb92f.png">

**Sources (that helped to resolve the issue)?**

- [chmod at linux.die.net](https://linux.die.net/man/1/chmod)
- [chmod at SS64](https://ss64.com/osx/chmod.html) 

---