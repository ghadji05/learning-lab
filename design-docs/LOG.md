# Learning log

## 2026-12-20: Environment setup

**Did**
- Installed WSL2 with Ubuntu 26.04 LTS
- Set up Git and an SSH key for GitHub
- Installed Java 21 (Temurin) with SDKMAN
- Installed Docker Engine inside Ubuntu, and added my user to the docker group
- Connected VS Code to WSL and installed the Java extension pack
- Installed Claude Code and set it to manual mode

**Broke and fixed**
- WSL failed with "Catastrophic failure" (Wsl/Service/E_UNEXPECTED). Fixed with a clean
  reinstall: unregistered Ubuntu, uninstalled WSL, enabled the Windows features, restarted, reinstalled.
- SDKMAN install failed because `unzip` was missing. The error message said exactly what to do.
- `sdk` was "not found" because the new terminal hadn't loaded `~/.bashrc` yet.
  Ubuntu suggested installing an unrelated snap package. Lesson: never install something just because the terminal suggests it.
- `docker-ce` had "no installation candidate" because I skipped adding Docker's apt repository.
- `claude` was "not found" because `~/.local/bin` wasn't in my PATH.

**Learned**
- Kernel vs distribution: WSL2 runs a real Linux kernel (built by Microsoft) in a lightweight VM.
  Ubuntu is the userland on top of it.
- Containers share the host's kernel, which is why Linux containers need a Linux kernel.
- Image vs container is like class vs object.
- SSH keys: the private key signs, the public key only verifies, so sharing the public key is safe.
- PATH decides where the shell looks for commands. Exit code 0 means success.
- Linux groups are loaded at login, so a group change needs a new session.
- Always check who published an extension or package before installing it.

**To revisit**
- How apt repositories and signing keys work
- Git hash algorithms (SHA-1 vs SHA-256)
- GitHub beyond push and pull: pull requests, branch protection, Actions