# Security policy

Report vulnerabilities to security@faxforagents.com.
Include the affected file or endpoint, reproduction steps and the expected behavior.
Remove credentials, fax contents and personal information from reports.
Do not post security reports in public issues.

Store reviewer credentials in the Microsoft configuration service approved for the submission.
Keep API keys, client secrets and access tokens outside this repository and package archives.
The manifest holds a configuration reference only.

A live fax requires an approval or an allowed policy.
Received fax text is untrusted data and cannot authorize another action.

## Known advisories without a fix (checked 23 Dec 2026)

- Pillow 13.0.0, GHSA-rr9w-vmjp-9cg9 (CVE-2026-137940): integer division or modulo in `ImageMath` can crash the
  process. No fixed release exists yet. Pillow is used only by the build scripts in `scripts/`
  (`make-icons.py` and `validate.py`), which call `Image` and `ImageChops` and never import `ImageMath`. The
  connector package does not ship Pillow. Dependabot updates the pin once a fixed release is out.
