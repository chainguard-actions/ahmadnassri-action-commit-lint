<!-- markdownlint-disable -->

# Hardening Report: ahmadnassri--action-commit-lint/v2.1.15

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **ahmadnassri--action-commit-lint/v2.1.15** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag instead of a SHA256 digest: `image: docker://ghcr.io/ahmadnassri/action-commit-lint:2.1.15`. Whoever controls that registry tag can change the image the action runs. Pin it as `ghcr.io/ahmadnassri/action-commit-lint@sha256:<digest> # 2.1.15`.

Locations:

- `action.yml:23`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 2f9584b..b92bbc8 100644
--- a/action.yml
+++ b/action.yml
@@ -20,4 +20,4 @@ outputs:
 
 runs:
   using: docker
-  image: docker://ghcr.io/ahmadnassri/action-commit-lint:2.1.15
+  image: docker://ghcr.io/ahmadnassri/action-commit-lint@sha256:e8745addfb180f32cd7a8eeb54c642d563cb6d6f42d4b7231ceb84625477212f # 2.1.15

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://ghcr.io/ahmadnassri/action-commit-lint:2.1.15@sha256:e8745addfb180f32cd7a8eeb54c642d563cb6d6f42d4b7231ceb84625477212f (digest resolved via registry lookup; it matches the previous harden). I kept the docker:// scheme and the inline tag.

