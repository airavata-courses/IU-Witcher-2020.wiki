After following the available online documentation strictly we made a security group, a network, a sub-network, and a router. The key generated locally for the instance access was added to the key pairs along with 2 keys that needed were needed for the access by the TA's available on canvas.

The security group rules weren't good by themselves and I had to add the rule for ALL TCP and ALL UCP ports as the rule and remove the ones which are its subset. This is a necessary step that is needed for the cluster to be built among the 1 master and 3 slave nodes. It took some trial and error methods of trying to build a cluster which eventually redirected us to the fact that the security group was anomalous.

Then we generated 3 instances with the recommended values for the arguments to be filled in while generating those. Thereafter the floating IPs were allocated to them. 1 master instance and 3 slave instances were generated for the cluster.

After following the strict guidelines we were able to generate the cluster with all the nodes in the Ready state. Anyone with the keys as uploaded on the GitHub in the respective keys in the default .ssh directory was able to ssh into the instance.