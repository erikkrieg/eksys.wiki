In the event of power loss and the server node going down, the the K3S cluster may enter a bad state.

Generally this can be resolved by following the steps outlined in: https://docs.k3s.io/cli/etcd-snapshot

This involves reseting the server node back to some ETCD snapshot, then stopping the other HA nodes.