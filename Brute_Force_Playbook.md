Playbook: SSH Brute-Force Attack
Version: 1.0
Last Updated: 2025-09-05

1. Preparation
Systems: This playbook applies to all public-facing Linux servers.

Alerting: Detection rules are configured in Kibana (Rule: "SSH Brute-Force Attempt") for 10+ failed SSH logins from a single source IP within 5 minutes.

2. Identification (Triage)
Alert Received: An alert fires in Kibana showing multiple sshd "Failed password" messages from a single source IP.

Validation:

Verify the logs in Kibana to confirm the source IP, target username, and timestamps.

Check for any successful logins from the attacker's IP immediately following the attempts. KQL: process.name : sshd and source.ip : "ATTACKER_IP" and message : "Accepted password"

Severity: High. Active, unauthorized access attempt.

3. Containment
Short-Term: Block the attacker's source IP address at the firewall.

Command: sudo ufw deny from [ATTACKER_IP] to any port 22

Mid-Term: If the attack is distributed, consider temporarily restricting SSH access to known trusted IP ranges.

4. Eradication
Scan for Compromise: If a successful login was identified, the host must be considered compromised.

Check last command for login history from the attacker IP.

Review .bash_history for any commands executed.

Scan the system for malware or rootkits.

Remediate Weaknesses:

Disable password-based authentication for SSH; enforce key-based auth only.

Ensure all user accounts have strong, unique passwords.

5. Recovery
Restore Services: Re-enable SSH access from all sources once key-based authentication is enforced.

Monitor: Closely monitor SSH logs from the affected host for 24-48 hours to ensure the attack has not resumed from a new IP.

6. Lessons Learned
What went well? The SIEM rule successfully detected the brute-force attempt in near real-time.

What could be improved? Proactive hardening (disabling password auth) could have prevented the event entirely.

Action Items: Schedule a review to enforce key-based SSH authentication across all production servers.
