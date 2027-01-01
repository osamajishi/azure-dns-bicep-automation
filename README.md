# Deploying an Azure Public DNS Zone with Bicep

## Objective

Deploy an Azure Public DNS zone with a round-robin A record using Bicep, and validate name resolution against the authoritative Azure DNS name servers.

## Resources Created

- Public DNS zone `dnstest.site`, global location
- A record `www` with TTL 3600 pointing to `1.2.3.4` and `1.2.3.5` for round-robin resolution
- Azure DNS name servers `ns1-04.azure-dns.com`, `ns2-04.azure-dns.net`, `ns3-04.azure-dns.org`, and `ns4-04.azure-dns.info`
- Bicep template `bicep/main.bicep` with parameters for the zone name, record name, TTL, and target addresses

## Implementation

### 1. Define the DNS zone in Bicep

Defined the public DNS zone and the `www` A record in `bicep/main.bicep`, with the target IPv4 addresses supplied as an array parameter so the record set can hold multiple endpoints.

### 2. Review the deployed DNS zone

Opened `dnstest.site` in the Azure Portal and confirmed the zone was global, held 3 record sets, and was assigned the four Azure DNS name servers.

![Public DNS zone](images/01-public-dns-zone.png)

## Validation

Queried the authoritative name server directly from Azure Cloud Shell with `nslookup www.dnstest.site ns1-04.azure-dns.com`. Both `1.2.3.4` and `1.2.3.5` were returned for `www.dnstest.site`, confirming round-robin resolution.

![Validate DNS resolution](images/02-validate-dns-resolution.png)

## Key Learnings

- Azure Public DNS zones and authoritative name servers
- Defining DNS zones and record sets in Bicep
- Round-robin DNS with multiple A record addresses
- Record TTL configuration
- Validating resolution with `nslookup` against an authoritative server
