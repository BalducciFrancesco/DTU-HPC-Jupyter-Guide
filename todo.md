# TODO

Things that might be important to add to the guide but aren't covered yet.

- [ ] **1. File transfer**: `scp`, `sftp` and FileZilla via `transfer.gbar.dtu.dk`, plus drag & drop in VS Code's file explorer.
- [ ] **2. Windows support**: equivalent setup for Windows users (WSL, or PowerShell + OpenSSH, or PuTTY).
- [ ] **3. Preinstalled environments**: recommend the best Python setup based on needs (e.g. space, ad-hoc packages, ...).
- [ ] **4. Jupyter kernel location**: how to run the VS Code Jupyter kernel on an interactive node.
- [ ] **5. Choosing a queue**: how to read `classstat`, and `bqueues -u sXXXXXX` to see which queues you can use (courses sometimes get a temporary one).
- [ ] **6. Choosing hardware**: more cores (`-n`), spreading over hosts (`span[hosts=...]`), a specific CPU model (`select[model == ...]`).
- [ ] **7. GPU batch jobs**: GPU queues (`gpuv100`, `gpua100`, ...) and the `#BSUB -gpu` option.
- [ ] **8. Job arrays**: run the same script on many inputs.
- [ ] **9. Job dependencies**: start a job only after another one finishes.
- [ ] **10. Storage quota**: how much space home has, how to check usage, freeing space by clearing caches (e.g. conda/pip).
- [ ] **11. Command line basics**: short cheat sheet (`cd`, `ls -la`, `du -sh`, `nano`, ...) for newbies.
- [ ] **12. Performance**: how to use Numba for CPU loops and CuPy for NumPy replacement on GPU.
- [ ] **13. Job email notifications**: `#BSUB -N` and `-u` to get an email when a job ends.
