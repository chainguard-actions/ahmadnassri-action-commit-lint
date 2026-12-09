<!-- markdownlint-disable -->

# Hardening Report: ahmadnassri--action-commit-lint/v2.1.16

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **ahmadnassri--action-commit-lint/v2.1.16** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml line 23 sets the Docker image by a tag that can be changed, not by a sha256 digest: `image: docker://ghcr.io/ahmadnassri/action-commit-lint:2.1.16`. Anyone who can push to that tag can change the image this action runs. Pin it to a digest instead, e.g. `docker://ghcr.io/ahmadnassri/action-commit-lint@sha256:<digest> # 2.1.16`.

Locations:

- `action.yml:23`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index cf3b8b8..3acc3bf 100644
--- a/action.yml
+++ b/action.yml
@@ -20,4 +20,4 @@ outputs:
 
 runs:
   using: docker
-  image: docker://ghcr.io/ahmadnassri/action-commit-lint:2.1.16
+  image: docker://ghcr.io/ahmadnassri/action-commit-lint:2.1.16@sha256:c7e02e5c730dc5b3a1ee5f2a8ed07ffc0abdc83d019679b28747e725977e9b00

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image in action.yml to docker://ghcr.io/ahmadnassri/action-commit-lint:2.1.16@sha256:c7e02e5c730dc5b3a1ee5f2a8ed07ffc0abdc83d019679b28747e725977e9b00 (digest resolved via registry lookup, matches the previous harden). The docker:// scheme and the tag stay inline.

