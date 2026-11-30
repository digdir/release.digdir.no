---
title: ansattporten
date: 2026-11-30T10:11:11Z
environment: prod
---
- Library upgrades
- ci: workflows
- ID-6903: Set limit for the scheduled washjob (#129)
- Pin Jackson 2.x3.x BOM versions to fix CVEs reported by trivy
- Formatting tabs to spaces
- Set limit for the scheduled washjob
- Trigger PR checks
- Update README
- Add lightweight mock for running user-service locally
- Start bulk wash with a success event
- Fix ignoring unit tests
- Fix ignoring unit tests
- Run bulk-wash and event-wash under the same ShedLock
- Update to golden path workflows
- Satisfy Trivy
- Add test for failed status update
- Size bulk-wash lock lease to outlast a slow run.
- ID-6871 Increase bulk-wash frequency and batch size
- ID-6871 Record post-retry 409 conflicts as failed events
- ID-6871 Retry once on concurrent update conflict
- Update max lock time
- Dont  wash users with a failed update
- Fix duplicate bean name for freg-client
- update Readme.md
- Implement routine for washing inactive users
- Update .gitignore
- Bean methods dont need to public
- Add Feign client for fetching from freg-gw
- Add new bulk endpoints of user service API

