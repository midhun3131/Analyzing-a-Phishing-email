# Analyzing-a-Phishing-email
# Obtain a Sample Phishing Email
Copy a sample phishing email from a trusted cybersecurity training source from PhishTank.
Save it in .txt format for analysis.
# Examine the Sender’s Email Address
Check:
Domain does not match the supposed organization firstgenericbank.com
Misspellings and unusual characters.
Finding:
Sender claims to be from First GenericBank but email originates from http://www.firstgenericbank.com.account-updateinfo.com.
# Analyze Email Headers
Extract email headers
Used online header analyzers like Google Admin Toolbox Messageheader, MXToolbox.
Look for:
SPF/DKIM/DMARC failures.
IP address mismatches.
“Received from” chain anomalies.
Finding:
Email originated from a non-FirstGenericBank IP located in Russia, while claiming to be from US servers.
# Identify Suspicious Links or Attachments
Hover over links (DO NOT CLICK) to check real destination URLs.
Check for:
URL shorteners (bit.ly, tinyurl).
Mismatched domains - accounts@firstgenericbank.com.
Attachments with executable or macro-enabled files (.exe, .scr, .xlsm).
# Check for Grammar and Spelling Errors
Phishing emails often contain awkward phrasing or errors.
Finding:
“Your acount have been limited, Please verify to contiune use.”
update your account information. If you do not do this within 48 hours of receipt of this e-mail, you will not be able to use your First Generic Bank account for 30 days.
# Summarize Phishing Indicators
Create a list of all red flags found:
Spoofed sender address.
SPF/DKIM/DMARC failure.
Links redirecting to malicious domains.
Urgent and threatening language.
Poor grammar and spelling errors.
Mismatched URLs and fake login pages.
# Final Deliverable: Report
Format
Introduction: Explain purpose of the analysis (detect phishing traits).
Methods Used: Tools and steps followed (header analysis, link checks).
Findings: Specific phishing indicators discovered fake sender, mismatched URLs and domains.
Conclusion: Summarize why this is phishing and recommend user actions (do not click, report email).
Outcome:
Demonstrates ability to dissect and analyze phishing emails.
Builds awareness of phishing tactics.
Strengthens email threat analysis and reporting skills.


