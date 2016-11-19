Configuration file parameters:

<table>
<tr>
   <th>Entries</th><th>Required?</th><th>Description</th>
</tr>
<tr>
   <td>log4j.*</td><td>-</td><td>Please refer to log4j documentation</td>
</tr>
<tr>
   <td>zookeeper</td><td>yes </td><td>ZooKeeper's connection address (i.e. <code>localhost:2181</code>)</td>
</tr>
<tr>
   <td>thread.pool.size</td><td>yes</td><td>Number of maximum concurrent capture handlers.</td>
</tr>
<tr>
   <td>affinity</td><td>optional</td><td>Comma-delimited list of datasources to be considered affine to this node. Since datasources and handlers are common to all cluster's nodes, the <code>affinity</code> parameters allows to limit which datasources will be processed by the node. For example, sources <code>db1</code>, <code>db2</code> and <code>db3</code> are shared among nodes <code>agent-1</code> and <code>agent-2</code>. Adding the entry <code>affinity=<i>db2,db3</i></code> to the configuration file of node <code>agent-2</code>, this specific node will not instantiate any handler assigned to datasource <code>db1</code>.</td>
</tr>
</table>