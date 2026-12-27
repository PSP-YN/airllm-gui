# Audit Limitations — airllm-gui

1. Static review focused on core Python loading, persistence, Tauri process wiring and Android model/chat paths; it did not inspect every tracked line.
2. GitHub remote API cannot reveal local working-tree changes, ignored files, local-only branches or unpushed work.
3. No Python packages were installed, so no code was executed.
4. No Tauri, Vite, Cargo, Android Gradle or APK/AAB build was run.
5. No desktop packaged app was installed or launched.
6. No Android emulator or physical device was used to load the model files.
7. No model was downloaded and no destructive delete_original operation was invoked.
8. No malicious model repository, pickle checkpoint or other exploit was tested.
9. No dependency, SBOM, licence, model licence or signature audit was executed.
10. No benchmark, user interview, paying customer or revenue evidence was verified.
11. No secrets, user data, releases, deployments, repo settings or GitHub Actions configuration were changed.

Assessment status: PARTIAL / NOT COMPLETE.