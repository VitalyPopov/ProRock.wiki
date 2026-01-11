ProRock is built around a small set of core ideas.  
Understanding these concepts makes everything else feel simple and predictable.

## Basite

**Basite** is the foundation for all ProRock object models.

It provides:
- plain Delphi object classes (PODOs),
- automatic creation of nested objects,
- automatic cleanup at the root level.

You work with normal Delphi objects, not DOM trees or loose key/value structures.

## MetaBank / MetaModel

**MetaBank** stores metadata describing classes, properties, and their relationships.

This metadata:
- is built once,
- is reused during parsing and serialization,
- removes the need for repeated RTTI scanning.

A **MetaModel** is the set of generated or declared types registered in MetaBank.

## Xmlite

**Xmlite** is the XML layer built on top of Basite and MetaBank.

Its goals are:
- fast parsing and serialization,
- predictable behavior,
- robustness over strict validation.

Xmlite maps XML directly to object graphs defined by the MetaModel.

## How this fits together

- **Basite** defines how objects live.
- **MetaBank** defines how objects are described.
- **Xmlite** defines how XML maps to those objects.

If you need schema-driven models, continue with [[ProRocket]].
