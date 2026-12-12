# DNS

DNS records for all in-scope Login domains, hosted on **OVHcloud** (region
`ovh-ca`). Zones are created out of band; this stack manages only the records.
The domain list is `local.managed_domains` in `locals.tf`. Add new domains there.

The 5 domains on Domeneshop managed DNS (`ns*.hyp.net`: agni.no,
ingalinjeforeningen.no, lnga.no, lngalinjeforening.no, tekkom.no) are not in that list.

## Required secrets

State (OVH Object Storage, S3-compatible):
- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`

OVH API (DNS records):
- `OVH_APPLICATION_KEY`
- `OVH_APPLICATION_SECRET`
- `OVH_CONSUMER_KEY`
