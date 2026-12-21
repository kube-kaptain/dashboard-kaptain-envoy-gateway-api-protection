# Dashboard Kaptain Envoy Gateway Api Protection

Protection for the route agents push reports on, through Envoy Gateway, as a
bundle to deploy with the product.


## What It Does

Agents push their reports to
[dashboard-kaptain-product](https://github.com/kube-kaptain/dashboard-kaptain-product)
on a route of their own, which is often open to the internet. Without this
bundle the api is the only thing that checks who is calling. With it, a
request has to get past Envoy Gateway first:

| Layer            | Who checks it  | What is asked                                             | Refused with |
|------------------|----------------|-----------------------------------------------------------|--------------|
| Address list     | Envoy Gateway  | The caller's address is on the list                       | 403          |
| Edge key         | Envoy Gateway  | The request carries the key, in `x-dashboard-kaptain-edge-key` | 401     |
| Rate limit       | Envoy Gateway  | Reports are not arriving faster than the ceiling          | 429          |
| Agent token      | The api        | The token is the one for the environment named            | 418          |

The edge key is one key shared by every agent. It is not the agent's token,
which says which environment it is. Envoy Gateway takes the key off the
request before passing it on.

A 418 therefore always means the request reached the api and the api turned
it away. The api's log says why.

**It has not been deployed.** Its fields are those of the SecurityPolicy and
BackendTrafficPolicy in Envoy Gateway 1.10.0.


## What an Environment Must Give It

| Token                                                   | What it is                                                         |
|---------------------------------------------------------|--------------------------------------------------------------------|
| `DashboardKaptainEnvoyGatewayApiProtection/AllowedCidrs` | The addresses agents may call from, as CIDR ranges separated by commas |
| `DashboardKaptainEnvoyGatewayApiProtection/EdgeKey`     | The edge key, which is a secret                                    |

There is no default list of addresses, so that leaving the route open to
everyone is something chosen. To choose it, give `0.0.0.0/0, "::/0"`.

The list is put into the manifest as it is given. A range that begins with a
colon, as `::/0` does, has to be in double quotes, or the manifest will not
parse.

With defaults:

| Token                                                         | Default                        | What it is                               |
|---------------------------------------------------------------|--------------------------------|------------------------------------------|
| `DashboardKaptainEnvoyGatewayApiProtection/RouteName`         | `dashboard-kaptain-api-ingest` | The HTTPRoute to protect                 |
| `DashboardKaptainEnvoyGatewayApiProtection/RateLimitRequests` | `600`                          | How many reports, from everyone together |
| `DashboardKaptainEnvoyGatewayApiProtection/RateLimitUnit`     | `Minute`                       | In each `Second`, `Minute` or `Hour`     |

The rate limit is counted by each proxy by itself, so the ceiling in all is
the limit times the number of proxies.


## What Each Agent Needs

The same edge key, as the secret `DashboardKaptainAgent/EdgeKey` where
[dashboard-kaptain-agent](https://github.com/kube-kaptain/dashboard-kaptain-agent)
is deployed. An agent that has one sends it. One whose edge key is empty
sends none, and is refused here.


## The Caller's Address

The address list goes by the address Envoy Gateway takes to be the client's.
Behind a load balancer that is only right if the gateway has been told how
to find it: see `ClientIPDetection` in Envoy Gateway's ClientTrafficPolicy.
