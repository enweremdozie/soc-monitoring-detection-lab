Analyze Post-Login Activity

After confirming a successful login occurred following multiple failed attempts, the analyst must determine what actions were performed after authentication.

The goal is to identify signs of account misuse, privilege escalation, or continued attacker activity.

Investigation Search

Run the following Splunk search:

index=* Account_Name="<user>" EventCode IN (4672,4634,4624)
| sort _time
| table _time host EventCode Logon_Type


Replace <user> with the affected account.

Events to Review
Event ID	Meaning	Analyst              Concern
4624	    Successful login	         Confirms authentication
4634	    Logoff event	             Indicates session ended normally
4672	    Special privileges assigned  Possible admin privilege escalation



What the Analyst Is Looking For
Normal Behavior:

Successful login followed by logoff

No privilege escalation events

Activity consistent with normal user behavior

Example:

4625 → 4625 → 4624 → 4634




Suspicious Behavior

Successful login with no logoff

Multiple additional logins shortly after

Activity across multiple hosts

Example:

4625 → 4625 → 4624 → additional 4624 events




High-Risk Indicators

Event 4672 appears after login

Indicates administrative privileges were granted

Example:

4624 → 4672

This may indicate:

privilege escalation

administrative account compromise

attacker persistence

Analyst Decision Guidance
Observation	                          Action
Normal login pattern	              Close alert as false positive
Suspicious activity	                  Escalate to Tier-2 analyst
Privilege escalation detected	      Initiate incident response procedures