WSL (Windows Subsystem Linux) - 

```
# Windows Subsystem for Linux (WSL & WSL2)|
# By the way, why "for Linux"? It's interesting title|

# Management commands
wsl --install
wsl --list --online # or "wsl -l -o"
wsl --list --verbose # or "wsl -l -v"
wsl --set-default <Distro>
wsl --unregister <Distro>
wsl --status 
wsl --update 

# Running and stopping Distros
wsl
wsl -d <Distro>
wsl --shutdown
wsl --terminate <Distro>

# Export and Import (Backup) Distros
wsl --export <Distro> <FileName>.tar
wsl --import <Distro> <InstallLocation> <FileName>.tar
```

> До речі, WSL2 не може працювати з графічними застосунками Linux, тому не вірте ChatGPT, що можна користуватись програмами із екосистеми Linux (більшість програм не запускається, а якщо і запускаються - то вони не працюють коректно). WSL - це здебільшого термінальне середовище Linux