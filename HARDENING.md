<!-- markdownlint-disable -->

# Hardening Report: commitizen-tools--commitizen-action/0.27.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **commitizen-tools--commitizen-action/0.27.1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. Sub-rule (b) violation: The shell variable `$INPUT_WORKING_DIRECTORY` (which holds the value of `inputs.working_directory`, a workflow-controlled input) is expanded unquoted in the `cd` command on line 38 of entrypoint.sh: `cd $INPUT_WORKING_DIRECTORY`. An attacker-controlled value containing shell metacharacters (spaces, semicolons, command substitution, etc.) could alter the command's behavior. The variable must be double-quoted: `cd "$INPUT_WORKING_DIRECTORY"`.

Locations:

- `entrypoint.sh:38`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed entrypoint.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/entrypoint.sh b/entrypoint.sh
index 9e3c655..6bd12eb 100755
--- a/entrypoint.sh
+++ b/entrypoint.sh
@@ -35,7 +35,7 @@ echo "${PIP_CMD[@]}"
 echo "Commitizen version: $(cz version)"
 
 if [[ $INPUT_WORKING_DIRECTORY ]]; then
-  cd $INPUT_WORKING_DIRECTORY
+  cd "$INPUT_WORKING_DIRECTORY"
 fi
 
 PREV_REV="$(cz version --project)"

```

Locations:

- `entrypoint.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, prior-fix

**Notes:**

Put double quotes around $INPUT_WORKING_DIRECTORY in the cd command in entrypoint.sh (line 38). This re-applies the previous harden's patch exactly. The rest of the script was left as upstream wrote it.

