## Listing Deployments

```
akash query deployment list --owner <your akash1.. address> --page 1 --limit 1000 --state active -o json | jq -r '.deployments[] | select(.groups[].state == "paused") | [ (.deployment | "block:"+.created_at, (.deployment_id | .owner, .dseq), .state), (.escrow_account | "escrowed:"+.balance.amount, "spent:"+.transferred.amount, .state), .groups[].group_spec.name, .groups[].state] | @csv' | column -s"," -t
```