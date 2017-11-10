# YConf 

## YConf Concepts

The Yconf concepts are the same of YCB (Yahoo! Configuration Bundles), this section only gives a high-level description of what are those concepts, so if you are not familiar with these, please consult the [YCB Documentation](http://twiki.corp.yahoo.com/view/Intlservarch/IntlArchConfigurationProposal).

A multi-dimensional configuration system is one that allows one to specify a "master" configuration (which are just a free structure, like JSON), and then "deltas" that modify this master structure depending on the "context". The context is a map (of keys to values) that defines a particular viewpoint of the user. Each "key" of this map is called "dimension" (examples of dimensions are "language", "environment" or "device"; examples of values for "environment" are "dev" or "prod").

Putting those names more precisely:

 * **dimension** - is an orthogonal configuration "axis" of possible values.
 * **context** - a context is a realization of dimensions and some associated values.
 * **delta** - a delta is a partial application of some configuration changes. Each delta is associated with a context.
 * **master**  - master is a special case of a context where every dimension value has the special value "*any*".

### Example

This example is going to be used by the algorithm example, so let's put it forward here. Configuration files can be defined in JSON or YAML, and must follow a defined structure.

A configuration system is defined by two parts: 1) a dimension description, and 2), a collection of deltas.

The dimensions description is a list of dimensions (by order of importance), where the first name is the dimension "name", and then there's a hierarchical structure of possible dimension values:

```yaml
- runtime:
    client:
    server:

- device:
    android:
    blackberry:
    iphone:
    ipad:

- environment:
    development:
        dev:
        test:
    production:
        stage:
        prod:

- lang:
    en:
        en-US:
        en-GB:
        en-CA:
    es:
        es-ES:
        es-MX:
```

For example, the "runtime" can realize, in a context, the value "client" or "server" or "*any*" (which is always implicit).

Hierarchical values are ones that inherit from their parents, so for example, in the "environment" dimension, "dev" and "test" are both special cases of "development" (which is, in turn, a special case of "*any*").

For the sake of variety, the deltas are split into two files, one YAML and another JSON. A delta definition file must contain a list of Delta objects. A delta object is a free-form structure that optionally contains a special key called "settings", that defines a context. If "settings" is not defined or is empty then is the same as master (all dimension values equal to "*any*").

A context always defines all dimension values, the ones that are not explicitly defined defaults to "*any*":

```yaml
# delta 1 (master)
- settings: {}

  location_backend:
      hostname : geo.data-example.com
      path     : /data/fetch

  features:
      use_library_x     : true
      use_library_y     : false
      library_z_version : 7

# delta 2
- settings:
    runtime: client

  features:
      use_library_x: false

# delta 3
- settings:
    environment: development

  location_backend:
      hostname: mock.geo.data-example.com
``` 

delta 4 and delta 5 respectively (for reference later):
```json
[
    {
        "settings": {
            "environment": "dev"
        },

         "location_backend" : {
              "hostname": "dev.geo.data-example.com"
         }
    },
    {
        "settings": {
            "runtime" : "client",
            "device"  : "iphone"
        },

        "features": {
              "library_z_version": 9
        }
    }
]
```

Thus, the following behavior expected for the following example queries:

| Case | User context                           | Application of deltas (in order)
| -----|--------------------------------------- | ---------------------------------
| 1    | empty (master)                         | delta 1
| 2    | runtime=client                         | delta 1 >> delta 2
| 3    | runtime=client, environment=development| delta 1 >> delta 2 >> delta 3
| 4    | device=iphone, environment=dev         | delta 1 >> delta 5 >> delta 3 >> delta 4

Notes:

 * In case 1, all dimension variables are "*any*", thus matching only delta 1.
 * In case 3, the order of application reflects the order (of importance) defined in the dimensions description.
 * In case 4, since "dev" is a special case of "development", we need to apply "development" first and then "dev".

## Algorithm

The algorithm operates in a central data structure that we call "Projection Tree". The Projection Tree lives in memory and can be expensive to build, but it can be constructed offline (at configuration files preprocessing time), and then is subsequently used by the "projection algorithm" for configuration lookups. Thus, there are in fact two phases:

 1. offline: construction of the Projection Tree.
 2. online: run the query against the Projection Tree to get the user configuration.

### Projection Tree Construction

I will introduce the algorithm by using examples, that way I think is more didactical than exposing it just formally. Let's use the same configuration data described in the previous sections.

Internally, YConf uses a dimension value addressing system to identify a given dimension value and it's hierarchical relationship. You can think of each dimension as a tree, where the root is the "*any*" value and then the children are the first immediately defined values, and their children are the special cases, and so on.

At each node, a child is zero-based indexed, so a specific value in any place of the three can be addressed by a list of indexes. The following picture depicts how the example dimension values can be represented in this dimension tree:

![Dimension Tree](https://github.com/rodrigosetti/yconf/raw/master/images/dimension-tree.png)

By using the dimension tree, for each dimension value, there is an associated list of indexes that correspond to the addressing of that value. Here represented a commented dimension description file:

```yaml
- runtime:
    client: # 0
    server: # 1

- device:
    android:     # 0
    blackberry:  # 1
    iphone:      # 2
    ipad:        # 3

- environment:
    development: # 0
        dev:     # 0, 0
        test:    # 0, 1
    production:  # 1
        stage:   # 1, 0
        prod:    # 1, 1

- lang:
    en:          # 0
        en-US:   # 0, 0
        en-GB:   # 0, 1
        en-CA:   # 0, 2
    es:          # 1
        es-ES:   # 1, 0
        es-MX:   # 1, 1
```

The implicit "*any*" value has the addressing equal to `[]`, the empty list.

After this step, we're ready to build the projection tree. The projection tree has the following structure:

 * The depth of the tree is the number of dimensions + 1.
 * Each internal level of the tree corresponds to a dimension, starting from the most important (the root) and following the respective dimensions.
 * The leaf level of the tree corresponds to individual deltas.
 * The edges of the tree correspond to dimension values.

The projection tree is a way to address the deltas. We can build the projection tree with the following algorithm:

 1. start with an empty tree
 2. for each delta:
 2.1. insert the delta in the tree (if already exists, merge it)

The way we insert the delta in the tree is by following the edges (or creating an edge) from each dimension node to its children. An edge corresponds to the specific dimension variable for the delta's context.

The projection tree has these nice properties:

 * it "collapses" redundant deltas (the ones that have the same context)
 * you can find a delta content in the tree in linear time to the number of dimensions (no matter the number of deltas).

Here's the diagram of the tree for our example:

![Projection Tree](https://github.com/rodrigosetti/yconf/raw/master/images/projection-tree.png)

### Configuration Queries

A configuration query consists of a user context. To build the final configuration we need to lookup in the projection tree, all the deltas that match the context query - in order, from the most generic to the most specific - merge then (in that order), and return to the client.

The projection algorithm is recursive, and it operates on a given tree's node:

```python
def find_delta (context, node):
    if node is Leaf:           # i.e. is delta
        return node.content    # the delta's configuration content

    dimension_value = context[0]

    result = {} # an empty config object (as identity) for merging on top of it
    for try_dimension_value in postfixes(dimension_value):
        # if as an edge with that particular dimension variable:
        if try_dimension_value in node.edges:
            result = merge(result, find_delta(context[1:]) )

    return result
```

For a query, the algorithm is called with the user context, and the projection tree root node as arguments, respectively.

Notes:

 1. `postfixes` return all the postfixes for a list (including the empty list, which is a postfix of all lists), _e.g._ `postfixes([3, 2, 1]) == [[3, 2, 1], [2, 1], [1], []]`. This is used to calculate the order of lookup for a hierarchical dimension value.
 2. `merge(X, Y)` will return the merged configuration data of `X` and `Y`, giving preference to `Y`.
 3. `context[0]` accesses the next dimension value in the context, and `context[1:]` sends the "rest" of the dimension values to the recursive call.

This algorithm has one nice property: It will not search in the entire space of context (which is exponential to the number of dimensions), instead, it will ignore entire subtrees if that dimension value was never defined for that specific path in the deltas.

The algorithm is **linear** to the number of deltas that matches a given context query, and that is the best one can get theoretically since we have to consider all the matching deltas anyway for merging.

### Comparison with YCB

YCB's query algorithm generates the lookup order (the delta contexts it needs to consider).

Since the lookup order is exponential to the number of dimensions, YCB relies on the cache to guarantee in most cases an `O(1)` complexity. Also, YCB relies on the fact that statistically, the context space distribution, is not uniform ( _e.g._ usually when network=internal, language=en-US).

But, when the number of dimensions grows, the exponential number of contexts is so big we have a memory bottleneck in the cache. Thus, YCB is not a scalable solution for a big number of dimensions.

Yconf, on the order hand, has the lookup time tied linearly to the number of deltas that matches a query context - that of course, grows to the number of dimensions, but just as much we add complex configuration deltas.

Taking the caching layer apart, since both systems can implement that, Yconf is superior to YCB in the lookup time, because of the fact that YCB have to lookup the entire (exponential) list of matching contexts - while Yconf, by using the projection tree, performs a smart search by pruning entire search paths that are not defined as delta definitions.
