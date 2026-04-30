# cold-nodes
When cold nodes hit full disks, you're racing against the watermark thresholds before things get ugly. Here's how I'd work through it:

**1. Confirm the situation first**

Check current disk usage and which watermarks have been crossed:

```
GET _cat/allocation?v&h=node,disk.percent,disk.used,disk.avail,disk.total
GET _cluster/allocation/explain
GET _cluster/settings?include_defaults=true&flat_settings=true
```

Look for `cluster.routing.allocation.disk.watermark.low/high/flood_stage`. If you've hit flood stage (default 95%), indices on those nodes are already read-only and you need to clear that block once you free space:

```
PUT _all/_settings
{"index.blocks.read_only_allow_delete": null}
```

**2. Quick wins to buy time**

- **Force merge old read-only indices** on cold tier — reduces segment count and reclaims deleted doc space:
  ```
  POST <index>/_forcemerge?max_num_segments=1&only_expunge_deletes=false
  ```
  Watch I/O though — this is heavy. Run during off-hours.
- **Delete oldest indices** if your retention policy allows. Check ILM policy delete phase — sometimes indices linger because the policy never advanced.
- **Check for orphaned indices** that aren't managed by ILM at all: `GET _cat/indices?v&s=store.size:desc` and cross-reference against ILM-managed ones.

**3. Fix ILM if it's the root cause**

Often cold nodes fill because ILM isn't deleting or rolling to frozen tier. Check policy execution:

```
GET <index>/_ilm/explain
```

Look for stuck steps, errors, or indices that should have moved to frozen/delete phase but didn't. Common culprits: missing `delete` phase, frozen tier nodes not provisioned with searchable snapshot repo, or step retries failing silently.

**4. Move data to frozen tier (searchable snapshots)**

If you have a snapshot repo configured (S3 for FedRAMP — make sure it's a FIPS-compliant endpoint), migrate older cold indices to frozen. Frozen tier mounts indices from the repo so local disk usage drops dramatically. This is usually the right architectural fix for your kind of environment.

**5. Rebalance or add capacity**

- If only some cold nodes are full, check shard allocation — uneven shard sizes can skew this. `GET _cat/shards?v&s=store:desc` to find the heavy ones.
- Consider `cluster.routing.allocation.balance.disk_usage` settings (8.6+) to weight balancing by disk.
- Worst case: add cold nodes or expand EBS volumes. With federal SLAs you probably want this as a planned change rather than emergency.

**6. Prevent recurrence**

- Tune watermarks to give yourself more runway (e.g., low at 80%, high at 85%) so you get alerted earlier.
- Add a Watcher or Kibana rule on `_cluster/stats` disk usage — given your existing watcher infrastructure this fits naturally.
- Audit ILM policies quarterly to catch indices that escape lifecycle management.

The order I'd actually execute: confirm watermarks → clear any read-only blocks after freeing some space → force merge + delete obvious candidates → fix ILM → migrate to frozen → then think about capacity. What's the cluster version and roughly how full are the nodes right now?
