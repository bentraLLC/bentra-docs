# Issuing and changing a license (Bentra staff)

Plans and limits are documented publicly in [plans.mdx](../plans.mdx). Entitlements resolve in `organizations/entitlements.py` (`get_entitlements(org)`), and the plan numbers live in `organizations/plans.py`.

Customers never enter a license key. Bentra changes the account in place with a management command. The key (`lic_…`) is only a support reference.

```bash
# Upgrade an org's account (by org UUID or URL ID)
manage.py issue_license --org 3f2a…-uuid --plan business

# Enterprise deal: 250 platform users, 60 concurrent runs, an end date
manage.py issue_license --org k3j9x2m4pqrt --plan enterprise --users 250 --limit max_concurrent_runs=60 --expires 2027-10-31

# Any limit or extra feature
manage.py issue_license --org k3j9x2m4pqrt --limit max_concurrent_runs=10 --feature audit_logs

# White-glove: create the org on a new account and invite its first owner
manage.py issue_license --create-org "Acme" --owner-email it@acme.com --plan enterprise

# Local development: unlock everything everywhere
manage.py issue_license --all-orgs --plan enterprise
```

Changing one organization's license changes it for every organization on that account.

- **Team is self-serve.** Customers buy it through Stripe checkout in **Settings → Billing**: $499 a month, or $5,489 a year.
- **Business and Enterprise are sold by quote.** See below for Business.
- **API rate limits are never unlimited.** `issue_license --limit` refuses `unlimited` for `api_token_requests_per_hour`, `api_token_burst_per_minute` and `api_org_requests_per_hour`. Give a number of at least 1.

## Pricing a Business deal

Pack prices are internal. The public pages only say that Business starts at $1,499 a month and that the price rises with the limits.

The base is $1,499 a month. It includes 50 platform users, 250 requestors, 100 workflows, 10 runners and 10 concurrent runs.

| Pack | Adds | Price a month | Stripe product |
|---|---|---|---|
| Platform users | +10 platform users | $250 | `bentra_addon_users` |
| Requestors | +250 requestors | $200 | `bentra_addon_requestors` |
| Workflows | +50 workflows | $100 | `bentra_addon_workflows` |
| Runner | +1 runner and +1 concurrent run | $75 | `bentra_addon_runner` |

- **Monthly price** = $1,499 + the packs.
- **Annual price** = 11 x the $1,499 base (one month free) + 12 x the packs (packs have no annual discount).
- **Concurrent runs** always equal the runner count on Business.
- **Above about $4,000 a month**, offer Enterprise instead.

Example: 100 platform users, 500 requestors, 200 workflows and 20 runners.

| Line | Packs | A month |
|---|---|---|
| Business base | 1 | $1,499 |
| Platform users (+50) | 5 | $1,250 |
| Requestors (+250) | 1 | $200 |
| Workflows (+100) | 2 | $200 |
| Runners (+10) | 10 | $750 |
| **Total** | | **$3,899** |

Billed annually, that is $45,289 a year (11 x $1,499 + 12 x $2,400).

### The quote command

```bash
# Print the price and the Stripe Quote lines
manage.py quote_business --users 100 --requestors 500 --workflows 200 --runners 20
```

It prints the price and the lines to put on the Stripe Quote: Business base x1, plus each add-on product with quantity = the number of packs.

When the customer accepts the Quote, the Stripe webhook sets the account's limits from the add-on quantities. Nothing else to run.

```bash
# Only for a deal invoiced outside Stripe: apply the limits by hand
manage.py quote_business --users 100 --requestors 500 --workflows 200 --runners 20 --issue --org k3j9x2m4pqrt
```

`--issue` sets only the limits the deal raises above the Business base (and any already set by hand, so a smaller deal replaces a bigger one). It is refused while the account has a live Stripe subscription: hand-set limits win over the subscription's, so they would freeze the limits.
