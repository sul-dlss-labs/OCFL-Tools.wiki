OCFL v1 doesn't explicitly record the changes involved in creating a new version; it only captures the final state. It is possible to reconstruct the actions taken by inspecting the differences between the current version and version immediately prior.

## Add 
*new digest*, *new filepath*.

An 'add' action is when a new bitstream with a new filepath is introduced to an OCFL object. It is identified by a new digest value in the current manifest that references a new filepath.

## Update
*new digest*, *existing filepath*.

An 'update' action is when an existing filepath gains a new bitsteam. 

## Copy
*existing digest*, *new filepath*

A 'copy' sees a digest from the previous version, but with a filepath that did not exist in the previous version's state block.

## Move
*existing digest*, *missing filepath*, *new filepath*

A 'move' is shorthand for a copy-then-delete.

## Delete
*existing digest*, *missing filepath* **OR** *missing digest*, *missing filepath*.

There are two different deletes; one where an existing filepath (of several) is removed from the current version, and one where the last filepath (and thus, also the digest) is removed from the current version.
