# API overview
Skylink is defined as an abstracted tree of type-tagged entry structures,
  plus a set of call signatures which can carry such entries
  (called 'netops', for Network Operations).
There are a handful of standard types which can be reliably used cross-implementation.

For information on how to talk to Skylink endpoints over the network,
  see [[Skylink wire protocol]].

Skylink operations are also used within one Stardust implementation.
Passing Skylink operations allows for easier network transparency.
Since Skylink is an implementation detail at that point,
  nonstandard types can represent native value like pointers,
  and custom netops may be used as well.

# Entries
An Entry represents one node in a tree.
The only standard fields for any Entry are Type and Name.

Fields:
- Type: a well-known English name
- Name: a string of arbitrary tokens, using URI

## Folder
The only canonical entry to support nested entries.

Extra fields:
- Children: list of child entries, with required names

## String
Contains an arbitrary UTF-8 string value.

Extra fields:
- StringValue: the string's contents

## Function
Represents an entry that can be used with `invoke`.
Functions are invoked with up to one Input entry, and up to one Output entry.

No extra fields.

## Error
This is actually just another String type for the moment.
Use it when conveying errors.
Having Errors as a primitive allows for easier fault checking.

Extra fields:
- StringValue: the error message

## Unknown
Nonstandard entries are replaced with 'Unknown' entries
  when they are observed by software that doesn't understand them.
Consider it like Missingno, or the Unicode replacement character `�`.
Seeing an Unknown usually points to a design failure,
  or partial Skylink implementations.

Extra fields:
- StringValue: the error message

# Operations

## ping
No request args.

Response:
- Ok: true

## get
Retrieves a shallow copy of a named Entry.
Folders include a list of children's names.
Strings and Files include their direct value.

Request:
- Path: absolute path to return

Response:
- Ok: if the path was found
- Output: a shallow export of that node, as an Entry

## enumerate
Lists the children of a Folder including types and string values.
Supports limited recursion and shape-matching.
Children are not nested in the output.
A simple linear list of fully-qualified entries is returned instead.

Request:
- Path: absolute path to Folder of interest
- Depth: default `1`. `-1` for unlimited
- ~~Shapes: array of paths to Shapes that everything should be matched against~~

Response:
- Ok: if the enumeration of Path was error-free
- Output: a Folder entry containing all nodes encountered,
  named with their path relative to Path

## invoke
Request:
- Path: absolute path to base.Function
- Input: optional Entry argument for the function
- Dest: optional path to store output

Response:
- Ok: if the function was invocable
  (note: not related to invocation success)
- Output: shallow export of the result Entry, unless Dest was set

## store
Request:
- Input: nested Entry to store
- Dest: absolute path to drop the new entry at

Response:
- Ok: if the entire operation was successful

## copy
Request:
- Path: absolute path to source entry
- Dest: desired absolute path to store a copy at

Response:
- Ok: if the copy operation was successful

## unlink
Request:
- Path: absolute path to unlink an entry from

Response:
- Ok: if the path is no longer in existence
  (note: doesn't mean it existed originally)