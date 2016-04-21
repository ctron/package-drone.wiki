I would like to start a proposal page for a query language in Package Drone.

The idea should be to filter artifacts for various operations, like generating features or for an extended cleanup aspect with more grouping and sorting options. So that instead of adding all OSGi bundles of a channel only a selected/filtered set of bundles is added. The query language should be:

* Easy to understand
* Easy to write
* Allow easy access to metadata
* Easily transformable to a meta data search (JPA criteria query)

# Suggestion #1

Use plain approach ...

`mvn:groupId = "groupId" and empty osgi:version`

# Suggestion #2

@see: https://wiki.eclipse.org/Equinox/p2/Query_Language_for_p2

Not that it's the ultimate solution but maybe a starting point for exploring the problem space.
