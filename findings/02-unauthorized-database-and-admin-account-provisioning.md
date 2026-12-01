# 02 - Unauthorized Database Access & Admin Account Provisioning

- **Target:** `https://www.nitminer.com` (NITMINER Admin Panel & TrustInn Platform)
- **Severity:** Critical
- **Evidence:**
  - [poc-admin-user-creation-terminal.jpg](../evidence/screenshots/poc-admin-user-creation-terminal.jpg)
  - [nitminer-admin-panel-access.jpeg](../evidence/screenshots/nitminer-admin-panel-access.jpeg)
  - [trustinn-premium-ui-access.jpeg](../evidence/screenshots/trustinn-premium-ui-access.jpeg)

## Summary

Using the exposed MongoDB connection string, direct database writes were demonstrated to provision both a Premium-tier user account (`TrustInn`, `VeriSol`, `VeriRust` enabled) and a full-privilege `admin` account (`newadmin@example.com`).

## Observed Impact

- **Arbitrary Premium Provisioning:** Created a normal user account with `Pro Plan`, `trialCount: 999`, and all product subscriptions active, reflected in the TrustInn UI (`✓ Premium`).
- **Full Admin Privilege Escalation:** Created an `admin` account with permissions `access_dashboard`, `manage_users`, `manage_payments`, `manage_refunds`, `manage_quotations`, `manage_subscriptions`, `view_analytics`, `access_inbox`, `system_settings`, and `manage_admins`, granting access to the NITMINER Admin Command Center.
