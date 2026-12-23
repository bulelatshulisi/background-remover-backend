# Background remover API resource management

Every agent owns cleanup for its work, including delegated jobs, retries, failure, cancellation and interruption.

## Before and during work

- Check the actual build filesystem, memory pressure, sustained swap activity, running jobs and open resources. Estimate peak space including scratch and rollback. Prefer 200 GB free and target at least 150 GB. Below 100 GB, warn and assess safe reclamation first. Below 50 GB, defer nonessential storage-intensive work.
- Reuse suitable SDKs, services, dependencies and devices with their owner’s knowledge. Under pressure serialize heavy jobs. Coordinate workers to avoid duplicate infrastructure. Pass along these rules and all approval limits. The lead verifies teardown.
- Track purpose, owner, exact ID or path, borrowed or new status, lifetime and release command before provisioning. Use private per-run scratch, bound logs and monitor growth. Set up traps, scoped cleanup or unconditional CI finalizers before starting jobs. Keep essential evidence separate from scratch.

## Definition of done

- Complete and verify the work. Preserve valuable changes, original data and minimum diagnostic evidence even on failure. Close owned processes, listeners, automation and devices. Remove verified disposable task downloads, dependencies, builds, reports, recordings, test databases, containers, images, empty disposable volumes, VMs, devices and previews. Verify inactivity and deletion. Stopping alone leaves files behind.
- Check active handles, Git history, unpublished commits, locks, staged, unstaged, ignored and untracked files, submodules and unique configuration. Retire only authorized idle integrated worktrees through Git. Verify reconstruction before deletion. Never infer ownership from age or location. Protect borrowed resources, agent sessions, persistent data, personal files, credentials, signing material, backups and cloud-synced copies.
- Keep useful latest production, active QA, staging, development and store review artifacts. Retire superseded local outputs after checking support obligations. Preserve essential symbols, release metadata, checksums, retained clients, fixtures, rollback, legal records and incident evidence. Bound disposable CI retention and move required evidence into verified independent storage before expiry.
- Never erase device data without explicit approval. Preserve offline queues, accounts, media, keys, pairing and upgrade state. Keep runner capacity available. Respect incident locks, including the Mac’s `~/.local/state/dev-with-container/storage-incident` freeze on all Docker and Colima lifecycle operations. Never schedule destructive maintenance.
- For substantial work, report created, removed and retained resources, owners, reasons, retirement conditions and remaining actions. Measure actual filesystem free bytes immediately before and after cleanup batches, including concurrent activity. On the development Mac use `~/.local/bin/dev-storage-audit`. Directory sizes alone cannot establish recovery.

## Project safeguards

Keep original images, client data, configuration and model provenance private. Use synthetic images for tests. Reuse compatible model downloads. Verify the exact model is recoverable before removing a cache. Protect Compose volumes and avoid global pruning.
