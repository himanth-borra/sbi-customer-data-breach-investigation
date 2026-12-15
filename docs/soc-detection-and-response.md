# SOC detection and response lessons

This is defensive guidance derived from the public incident narrative. It is not a claim that SBI lacked any particular control.

## Detection opportunities

### Authentication and authorization
Monitor:
- repeated authentication failures followed by unusual success;
- token use from unusual devices, networks or geographies;
- access to customer records outside the user's normal role;
- one identity accessing many unrelated customer objects;
- service-account activity outside its baseline.

### Bulk collection and exports
Alert on:
- unusually high record-read volume;
- large CSV/JSON/PDF generation jobs;
- repeated enumeration or pagination patterns;
- exports outside normal business hours;
- large numbers of customer records accessed by one session/principal.

### API telemetry
Capture and correlate:
- user/service principal;
- route or operation name;
- safe/tokenized object identifier;
- authorization decision;
- request volume and response size;
- source network and session/device identifiers;
- export job ID and destination.

Do not log full customer PII, passwords, secrets or session tokens.

### Exfiltration
Monitor:
- outbound traffic spikes;
- unusual destinations;
- large transfers from application tiers;
- unexpected object-storage downloads;
- compression or staging activity on servers that do not normally package data.

## Incident response checklist

- [ ] Activate incident response, legal and privacy stakeholders.
- [ ] Preserve application, API gateway, identity, database, endpoint and network logs.
- [ ] Document time zones, clock offsets, retention gaps and collection methods.
- [ ] Identify affected systems, identities, data classes and time window.
- [ ] Contain compromised identities/tokens and vulnerable application paths.
- [ ] Validate object-level authorization for every record and export operation.
- [ ] Review bulk reads, export jobs and outbound transfers.
- [ ] Determine whether data was copied, staged, sold or redistributed.
- [ ] Notify regulators, law enforcement and affected individuals as required.
- [ ] Rotate credentials/secrets where evidence warrants it.
- [ ] Independently test remediation and conduct a post-incident review.

## Vendor-neutral detection logic

```text
IF principal performs unusually_many distinct_customer_record_reads
   AND activity exceeds principal_baseline
   AND activity is not tied to an approved batch/export job
THEN raise HIGH severity alert
```

```text
IF export_job.response_bytes > approved_threshold
   OR export_job.record_count > approved_threshold
   AND destination_or_time_is_unusual
THEN raise HIGH severity alert
```

Tune thresholds against normal business workloads; static thresholds can create false positives.
