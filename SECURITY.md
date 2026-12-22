<!--
This comment is used to simplify checking local copies of the file. Bump this
number every time a significant change is made to this file.

AdGuard-Project-Version: 1
-->

# Security Policy

## <a href="#scope" id="scope" name="scope">Scope</a>

HttpBin is a public HTTP request and response testing service, a Cloudflare
Worker port of httpbin.org, available at https://httpbin.agrd.dev/. Some
endpoints send back the data the client sent; none share data between clients.

We assume the operator controls the Cloudflare account and the deployment
pipeline. We treat both as trusted.

The attacker we design against is any client of the service who sends crafted
HTTP requests: unusual headers, cookies, query parameters, or request bodies.

We treat nothing in a request as trusted. The service must not expose data of
other clients or of the account it runs on.

The closer a report matches the threat model above, the faster we act on it. See
[How we triage reports](#triage).

## <a href="#report" id="report" name="report">Reporting vulnerabilities</a>

Please report vulnerabilities through [GitHub Security Advisories][advisories].

> [!IMPORTANT]
> Please don’t open public issues for security vulnerabilities.

Please attach a minimal reproduction: a `curl` command against
https://httpbin.agrd.dev/, a short script, or local reproduction steps. Tell us
what the attacker controls and what they need.

### <a href="#report-email" id="report-email" name="report-email">Email</a>

You can also send a copy of your report by email to <security@adguard.com>. To
make sure that your report reaches us, please:

1. Include the words “AdGuard HttpBin” and “vulnerability” in the subject line as
   well as a short description of the vulnerability. For example:

   > AdGuard HttpBin vulnerability: possible XSS attack

1. Make sure that the message body contains a clear description of the
   vulnerability.

1. Keep the report short: describe the problem and how to reproduce it.

If we have not replied within 7 days, send a follow-up to <security@adguard.com>
with the word “vulnerability” in the subject line.

> [!TIP]
> See also AdGuard’s [Responsible Disclosure Program (PDF)][rdp].

[advisories]: https://github.com/AdguardTeam/HttpBin/security/advisories/new
[rdp]:        https://agrd.io/rdp

## <a href="#triage" id="triage" name="triage">How we triage reports</a>

We read every report and reply to each one that describes a concrete,
reproducible problem. If the report matches the threat model above, we aim for a
fix in a regular deployment and credit you in the advisory.

If a similar report has already been submitted, we will inform you about that.

Some reports only make sense with an attacker who controls the Cloudflare
account, the Worker runtime, or the deployment pipeline, or who uses the
service as intended, reading back their own request. For such reports, we may
not publish an advisory. If you are not sure where your report falls, write to
<security@adguard.com> and describe the issue.
