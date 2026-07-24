# Helpdesk Troubleshooting Methodology

## Purpose

Good helpdesk work is not just knowing commands. It is following a repeatable process, making the least disruptive change possible, confirming the result, and documenting what happened.

This is the workflow I will use during labs and when answering troubleshooting questions in an interview.

## My Troubleshooting Flow

| Step | What I do | Example questions or actions |
| --- | --- | --- |
| 1. Identify | Gather facts and restate the problem | What is the exact error? When did it start? What changed? |
| 2. Determine scope | Find out who and what are affected | One user, one device, one application, or the whole office? |
| 3. Check basics | Test the simplest likely causes first | Power, cables, Wi-Fi, account lockout, storage, restart status |
| 4. Form a theory | Use the evidence to choose a likely cause | DNS problem, bad credentials, stopped service, full disk |
| 5. Test the theory | Perform one safe test that can prove or disprove it | `ipconfig /all`, `nslookup`, process check, known-good account |
| 6. Apply a fix | Use the lowest-risk authorized solution | Reconnect, restart an application, correct a setting, unlock an account |
| 7. Verify | Confirm the original problem is resolved | Have the user repeat the task and test related functions |
| 8. Document or escalate | Record useful facts and hand off when needed | Symptoms, scope, tests, results, changes, outcome, next recommendation |

## Questions I Ask First

- Who is affected?
- What were you trying to do?
- What exactly happened?
- What should have happened?
- What is the full error message?
- When did it last work?
- Has anything changed recently?
- Can the problem be reproduced?
- Is there a workaround?
- How urgent is the business impact?

## A Simple Network Troubleshooting Sequence

For a user who says, “The internet is down,” I would avoid immediately assuming that the entire network failed.

1. Confirm whether one device, one website, one application, or several users are affected.
2. Check the physical connection or Wi-Fi status.
3. Use `ipconfig` to confirm the device has an IP address, subnet mask, and default gateway.
4. Use `ipconfig /all` to inspect DHCP and DNS details.
5. Test name resolution with `nslookup`.
6. Test reachability where appropriate with `ping` and route visibility with `tracert`.
7. Remember that firewalls can block ICMP, so a ping timeout by itself does not prove the network is down.
8. Test the actual application or service.
9. Record the results and escalate with evidence if the issue is outside my access level.

## Safe Troubleshooting Habits

- I gather evidence before changing settings.
- I make one change at a time so I know what affected the result.
- I avoid force-closing a process until less disruptive options have failed.
- I do not disable security controls simply to make an error disappear.
- I verify authorization before resetting passwords, changing access, or installing software.
- I protect user data and document any change I make.
- I escalate when the issue requires higher permissions, creates security risk, affects many users, or falls outside the approved support scope.

## Ticket Notes Template

```text
User / device:
Time reported:
Business impact:
Reported symptoms:
Exact error:
Scope:
Recent changes:
Tests performed:
Results:
Action taken:
Verification:
Final status:
Escalated to / reason:
```

## What a Good Escalation Includes

A useful escalation should let the next technician continue without repeating all of the same questions. I would include:

- A clear one-sentence problem summary
- User, device, location, and contact information
- Business impact and number of affected users
- Exact errors and relevant timestamps
- Steps to reproduce the issue
- Troubleshooting already completed
- Commands used and important results
- Changes already made
- Screenshots or logs when appropriate
- The specific reason I need assistance

## Interview Summary

If I am asked how I troubleshoot an issue, I would say:

> I first gather the exact symptoms, determine the scope and business impact, and check simple causes. Then I form a theory and use one safe test at a time to isolate the problem. After applying an authorized fix, I have the user verify the original task, check for related issues, document the result, and escalate with complete notes when the problem is outside my permissions or experience.

