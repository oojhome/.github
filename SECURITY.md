# Security policy

Please report security issues privately through GitHub's private vulnerability reporting on the affected repository. Do not open public issues for vulnerabilities.

Never commit plaintext secrets, private keys, or unencrypted state files. Secrets belong in `sops-nix`/SOPS or agenix encrypted files, or in repository/environment secrets for CI only.
