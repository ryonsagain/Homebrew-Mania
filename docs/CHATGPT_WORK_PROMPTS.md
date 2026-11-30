# ChatGPT Work recovery prompts

## Restore and build
Use the attached Homebrew Mania Master Development Kit. Extract it in the working container. Run `bash Scripts/build.sh verify`, then `bash Scripts/build.sh restore`. Inspect the Makefile and actual source before editing. Preserve the baseline. Use a separate HM_WORKSPACE for each revision. Run the compile, link and package stages, recording actual output. Do not ask for repeated approval. Deliver verified split PKG, source ZIP, logs and SHA256. Never claim a build succeeded without checking the output.

## Resume interrupted build
Inspect the existing workspace, process list, object timestamps and build log. If a build is still running, inspect its log rather than starting a duplicate. If stopped, rerun `bash Scripts/build.sh all` in the same workspace without cleaning. If a header changed, rebuild dependent objects (the original Makefile does not track headers). Use persistent terminal sessions if supported; otherwise a detached shell with a log and exit-status file may work within the active environment. Do not assume it survives a session reset. Never promise background progress. Verify the actual package and exit code.

## Restore after session loss
Locate the uploaded kit or ask for it if unavailable. Do not invent paths. Extract and verify checksums, then restore to a fresh workspace. Use the bundled host compiler, SDK and FFmpeg. If a dependency fails, report the exact error and inspect it before replacing anything.

## New revision
Copy the baseline to a separate workspace, update TITLE_ID, CONTENT_ID and VERSION, implement requested changes, archive source before building. Preserve runtime logs under /data/StepMania/Logs/ with revision-specific filenames. Keep existing gameplay, offline defaults and filesystem safeguards unless explicitly changed. Run a clean build for release validation. Hardware testing remains separate.
