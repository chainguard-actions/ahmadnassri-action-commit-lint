<!-- markdownlint-disable -->

# Hardening Report: ahmadnassri--action-commit-lint/v2.1.17

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **ahmadnassri--action-commit-lint/v2.1.17** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag instead of a SHA digest: `image: docker://ghcr.io/ahmadnassri/action-commit-lint:2.1.17`. Whoever controls that tag can change the image the action runs. Pin it to a digest, e.g. ghcr.io/ahmadnassri/action-commit-lint@sha256:<digest> # 2.1.17.

Locations:

- `action.yml:23`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 49d98bc..992226d 100644
--- a/action.yml
+++ b/action.yml
@@ -20,4 +20,4 @@ outputs:
 
 runs:
   using: docker
-  image: docker://ghcr.io/ahmadnassri/action-commit-lint:2.1.17
+  image: docker://ghcr.io/ahmadnassri/action-commit-lint:2.1.17@sha256:767aaac74a18760fab53e438b249fd337580f546a3ec494ee382b7ad2fa2aeae

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://ghcr.io/ahmadnassri/action-commit-lint:2.1.17@sha256:767aaac74a18760fab53e438b249fd337580f546a3ec494ee382b7ad2fa2aeae (digest from registry lookup), keeping the docker:// scheme and the tag.

