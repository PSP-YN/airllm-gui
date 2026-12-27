# Desktop Runtime and Packaging Review — airllm-gui

## Runtime wiring observed
The desktop Tauri frontend invokes Rust commands. Rust starts a Python interpreter from PATH and invokes scripts under the Tauri source manifest directory. Python then imports AirLLM and Transformers.

## Findings
1. Tauri config declares scripts/* as bundle resources, but Rust script_path() joins the path to CARGO_MANIFEST_DIR. Installed packages should resolve resources from Tauri's resource directory; the compile-time source path is not a reliable packaged path.
2. install_airllm invokes python -m pip install airllm --upgrade using whichever interpreter is found first on PATH. This can modify the user's system Python and can install a different public package version from this repository's checked-out library.
3. run_inference passes [prompt] directly to model.generate. The sample Python script tokenizes the prompt and sends input_ids. Use the tokenizer in the desktop script and pass correctly shaped model inputs.
4. The generation worker runs in a background thread; exceptions are not propagated and the TextIteratorStreamer is not guaranteed to close on failure.
5. Rust pipes stdout and stderr but reads stdout only in the active inference task. Large stderr can fill the pipe and block the child.
6. Stop handling kills the tracked child, but there is no explicit child timeout, process group cleanup or resource limit.
7. Preload reads a single line from stdout as JSON. Library logs can precede the expected structured response.
8. Preload and inference run in separate processes, so model preload does not keep a live model loaded for the later inference session.

## Recommended implementation
- Use a dedicated app-managed virtual environment or bundle a tested runtime; never pip-upgrade a global system interpreter.
- Pin AirLLM and all model/runtime dependencies.
- Resolve packaged script paths through Tauri's resource resolver.
- Use a typed JSON protocol with separate stdout for protocol events and stderr for logs.
- Drain both streams concurrently, enforce timeout and memory limits, propagate child exit status, and terminate process groups on cancellation.
- Tokenize input using the loaded model tokenizer and test generation with a tiny known model.
- Keep one model process alive between preload and inference only if lifecycle/error recovery is implemented safely.

No Tauri build or packaged installation was executed.